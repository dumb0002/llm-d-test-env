# llm-d-test-env


## Prerequisites

- kind
- kubectl
- kustomize
- jq


## Description

The deployment script in this repo is a modification of the scripts to deploy llm-d in a kind environment from the inference scheduler repo [here](https://github.com/llm-d/llm-d-inference-scheduler/tree/main).

These scripts were modified to deploy a customized EPP image that intercepts the request before it reaches the EPP scheduler layer and creates a simulated vLLM pod if there isn't one already available for a target inferencePool. The customized EPP source code is found in this repo: https://github.com/dumb0002/gateway-api-inference-extension/tree/mvp-phase1. 

Also, these scripts were modified to not deploy any simulated vLLM pod. Hence, any new deployment have an empty inferencePool. Futhermore, we modified the script to add the needed RBAC to allow the EPP to create pods and updated EPP to use a default scheduler profile from the upstream GIE.  

## Deploy Test Enviroment

### 1. Deploy the test enviroment:

```bash
export IMAGE_REGISTRY=quay.io/braulio/llm-d-epp
export EPP_IMAGE=epp
export EPP_TAG=v1
scripts/kind-dev-env.sh
```

The above script will create a kind cluster, deploy gateway inference and EPP with an empty inferencePool in the `default` namespace. After the deployment is completed you should see the following pods:

```bash
kubectl -n default get pods
```
Expected output:

```console
NAME                                           READY   STATUS    RESTARTS   AGE
food-review-endpoint-picker-5b68696fff-fl9rp   1/1     Running   0          7m59s
inference-gateway-istio-75d594787f-8nv64       1/1     Running   0          7m54s
```

### 2. Set up Prometheus:

Create the necessary ServiceAccount and RBAC resources:
```bash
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
helm install --namespace monitoring --create-namespace -f https://github.com/kubernetes-sigs/gateway-api-inference-extension/raw/main/config/observability/prometheus/values.yaml prometheus prometheus-community/kube-prometheus-stack \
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

Create a `ScaledObject` to enable KEDA to scale vLLM deployment trigged by the `inference_pool_auto_scaling_enabled` prometheus metrics emitted by the EPP.

```bash 
kubectl apply -f config/keda/keda-epp-scaledobject.yaml  
```

<!-- 
Forward the inference gateway service port to your local machine:
```bash
kubectl -n default port-forward service/inference-gateway-istio 8080:80
```

### 3. Send a Inference request inference gateway:

You can now make requests matching the IP:port of one of the access mode above:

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

### 4. List all the pods in the `default` namespace:

Now you should see a vLLM engine pod running:

```bash
kubectl -n default get pods
```
Expected output:

```console
k get pods
NAME                                           READY   STATUS    RESTARTS   AGE
food-review-endpoint-picker-5b68696fff-fl9rp   1/1     Running   0          2m23s
inference-gateway-istio-75d594787f-8nv64       1/1     Running   0          2m18s
vllm-test-8f75bc95b-nd7jx                      1/1     Running   0          14s
```

You can check the logs of the EPP. For example:

```bash
kubectl logs food-review-endpoint-picker-5b68696fff-fl9rp -f
```

The EPP creates a vLLM engine pod to handle this request. Expected output (snapshot of the relevant parts of the logs):

```console
{"level":"Level(-3)","ts":"2025-09-11T03:39:11Z","caller":"requestcontrol/vllm_engine.go:57","msg":"Deployment is NOT READY","x-request-id":"7e6ff91a-83e4-4ae8-8550-30bbb78052d6","objectiveKey":"","incomingModelName":"food-review","targetModelName":"food-review","priority":0}
{"level":"Level(-3)","ts":"2025-09-11T03:39:11Z","caller":"controller/pod_reconciler.go:50","msg":"Pod being reconciled","controller":"pod","controllerGroup":"","controllerKind":"Pod","Pod":{"name":"vllm-test-8f75bc95b-nd7jx","namespace":"default"},"namespace":"default","name":"vllm-test-8f75bc95b-nd7jx","reconcileID":"370adbef-1163-4c90-bd32-1de716b9c1a1"}

......

{"level":"Level(-3)","ts":"2025-09-11T03:39:17Z","caller":"requestcontrol/vllm_engine.go:54","msg":"Deployment is READY","x-request-id":"7e6ff91a-83e4-4ae8-8550-30bbb78052d6","objectiveKey":"","incomingModelName":"food-review","targetModelName":"food-review","priority":0}
{"level":"Level(-4)","ts":"2025-09-11T03:39:17Z","caller":"scheduling/scheduler.go:60","msg":"Running profile handler, Pick profiles","x-request-id":"7e6ff91a-83e4-4ae8-8550-30bbb78052d6","objectiveKey":"","incomingModelName":"food-review","targetModelName":"food-review","priority":0,"requestId":"7e6ff91a-83e4-4ae8-8550-30bbb78052d6","targetModel":"food-review","plugin":"single-profile-handler/single-profile-handler"}
```

**Note**: the EPP supports the following scenarios:

- <ins> vLLM deployment does not exist in the cluster</ins>: the EPP will create a new vLLM deployment using a default `deployment.yaml`
- <ins> vLLM deployment already exists in the cluster with zero replicas</ins>: the EPP will scale up the existing deployment replicas to one. Please, you must ensure that your `deployment.yaml` has the following `name` and `label`: 

```console
metadata:
  name: vllm-inference-server
  labels:
    app: food-review-inference-pool
```
 -->
