# llm-d-test-env


## Prerequisites

- kind
- kubectl
- kustomize
- jq


## Description

The deployment script in this repo is a modification of the scripts to deploy llm-d in a kind environment from the inference scheduler repo [here](https://github.com/llm-d/llm-d-inference-scheduler/tree/main).

These scripts were modified to deploy a customized EPP image that intercepts the request before it reaches the EPP scheduler layer and generates a customized prometheus metrics (`inference_pool_auto_scaling_enabled`) that is consumed by KEDA to scale from zero a vLLM deployment attached to an inferencePool. The customized EPP source code is found in this repo: https://github.com/dumb0002/gateway-api-inference-extension/tree/mvp-phase2-v2.

Also, these scripts were modified to not deploy any simulated vLLM pod. Hence, any new deployment have an empty inferencePool. Furthermore, we updated EPP `config` to use a default scheduler profile from the upstream GIE.  

## Deploy Test Enviroment

### 1. Deploy LLM-D:

```bash
export IMAGE_REGISTRY=quay.io/braulio/llm-d-epp
export EPP_IMAGE=epp
export EPP_TAG=v2
scripts/kind-dev-env.sh
```

The above script will create a kind cluster, deploy gateway inference and EPP with an empty inferencePool in the `default` namespace. After the deployment is completed you should see the following pods:

```bash
kubectl -n default get pods
```
Expected output:

```console
NAME                                           READY   STATUS    RESTARTS   AGE
food-review-endpoint-picker-5cc66b5dfc-djfzv   1/1     Running   0          19s
inference-gateway-istio-75d594787f-n496l       1/1     Running   0          15s
```

Create a vLLM deployment with zero replicas:

```
kubectl create -f  config/sim-vllm-deployment.yaml
```

Verify the deployment:

```bash
kubectl get deploy -l app=food-review-inference-pool
```

Expected output:
```console
NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
vllm-inference-server   0/0     0            0           11s
```

### 2. Set up Prometheus:

First, create the necessary ServiceAccount and RBAC resources for the EPP:

```bash
kubectl create -f /config/epp-metrics-rbac.yaml
```

Also, create the necessary ServiceAccount and RBAC resources for Prometheus:
```bash
kubectl create ns monitoring
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api-inference-extension/raw/main/config/observability/prometheus/rbac.yaml
```

Patch the metrics reader ClusterRoleBinding to reference the new ServiceAccount:
```bash
kubectl patch clusterrolebinding inference-gateway-sa-metrics-reader-role-binding \
  --type='json' \
  -p='[{"op": "replace", "path": "/subjects/0/namespace", "value": "monitoring"}]'
```

Add the prometheus-community helm repository:

 ```bash
 helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
 ```

Deploy prometheus:
```bash
helm install --namespace monitoring -f https://github.com/kubernetes-sigs/gateway-api-inference-extension/raw/main/config/observability/prometheus/values.yaml prometheus prometheus-community/kube-prometheus-stack \
  --set kubeStateMetrics.enabled=false \
  --set nodeExporter.enabled=false \
  --set grafana.enabled=false \
  --set alertmanager.enabled=false \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false \
  --version 61.7.0
```

Verify the Installation:

```bash
kubectl -n monitoring get pods
```

Expected output:

```console
NAME                                                   READY   STATUS    RESTARTS   AGE
prometheus-kube-prometheus-operator-65858596f6-dgskd   1/1     Running   0          8h
prometheus-prometheus-kube-prometheus-prometheus-0     2/2     Running   0          8h
```

Create a `Service` and `ServiceMonitor`to enable prometheus to scrape the EPP:

```bash
kubectl apply -f config/prometheus/epp-svc.yaml
kubectl apply -f config/prometheus/epp-svcmonitor.yaml
```

### 3. Set up KEDA:

Add the KEDA Helm Repository:
```bash
helm repo add kedacore https://kedacore.github.io/charts  
helm repo update
```

Deploy KEDA:
```bash
helm install keda kedacore/keda --namespace keda --create-namespace
```

Verify the Installation:
```bash
kubectl -n keda get pods
```

Expected output:

```console
NAME                                              READY   STATUS    RESTARTS      AGE
keda-admission-webhooks-7fc99cdd4d-mpfxv          1/1     Running   5             5d22h
keda-operator-54ffcbbfd6-mdmlw                    1/1     Running   0             169m
keda-operator-metrics-apiserver-c5b6f8b88-6tm84   1/1     Running   3             5d22h
```

Create a `ScaledObject` to enable KEDA to scale vLLM deployment trigged by our customized `inference_pool_auto_scaling_enabled` prometheus metrics emitted by the EPP.

```bash 
kubectl apply -f config/keda/keda-epp-scaledobject.yaml  
```

### 4. Send an Inference request to the inference gateway:

First, forward the inference gateway service port to your local machine:
```bash
kubectl -n default port-forward service/inference-gateway-istio 8080:80
```

Then, you can now make requests matching the IP:port of one of the access mode above:

```bash
curl -s -w '\n' http://localhost:8080/v1/completions -H 'Content-Type: application/json' -d '{"model":"food-review","prompt":"hi","max_tokens":10,"temperature":0}' | jq
```

After few seconds you should expect similar output:

```json
{
  "choices": [
    {
      "finish_reason": "length",
      "index": 0,
      "text": "The rest is silence.  Testing@, #testing "
    }
  ],
  "created": 1757561957,
  "do_remote_decode": false,
  "do_remote_prefill": false,
  "id": "chatcmpl-c89c45a4-80f2-42cc-9edd-4a4a8361c25c",
  "model": "food-review",
  "object": "text_completion",
  "remote_block_ids": null,
  "remote_engine_id": "",
  "remote_host": "",
  "remote_port": 0,
  "usage": {
    "completion_tokens": 10,
    "prompt_tokens": 1,
    "total_tokens": 11
  }
}
```

### 5. List all the pods in the `default` namespace:

Now you should see a vLLM engine pod running:

```bash
kubectl -n default get pods
```
Expected output:

```console
NAME                                           READY   STATUS    RESTARTS   AGE
food-review-endpoint-picker-5b68696fff-fl9rp   1/1     Running   0          2m23s
inference-gateway-istio-75d594787f-8nv64       1/1     Running   0          2m18s
vllm-test-8f75bc95b-nd7jx                      1/1     Running   0          14s
```


KEDA scale up the vLLM deployment to handle the request. You can check the logs from the KEDA operator pod. For example:

```bash
kubectl -n keda logs keda-operator-54ffcbbfd6-mdmlw -f
```


Expected output (snapshot of the relevant parts of the logs):

```console
2025-09-22T21:40:40Z	INFO	scaleexecutor	Successfully updated ScaleTarget	{"scaledobject.Name": "epp-scaledobject", "scaledObject.Namespace": "default", "scaleTarget.Name": "vllm-inference-server", "Original Replicas Count": 0, "New Replicas Count": 1}
2025-09-22T21:40:41Z	INFO	cert-rotation	CA certs are injected to webhooks
2025-09-22T21:40:41Z	INFO	grpc_server	Starting Metrics Service gRPC Server	{"address": ":9666"}
2025-09-22T21:43:10Z	INFO	scaleexecutor	Successfully updated ScaleTarget	{"scaledobject.Name": "epp-scaledobject", "scaledObject.Namespace": "default", "scaleTarget.Name": "vllm-inference-server", "Original Replicas Count": 0, "New Replicas Count": 1}
```


**Note**: KEDA will scale up any existing vLLM deployment. But in this test environment, you must ensure that your `deployment.yaml` has the following `name` and `label`: 

```console
metadata:
  name: vllm-inference-server
  labels:
    app: food-review-inference-pool
```
