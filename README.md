# Azure-AKS-Secure-Deployment-with-Istio-Monitoring

A production-style, AKS cluster with Istio (mTLS, traffic shaping), CI/CD (Azure DevOps), observability (Azure Monitor + Prometheus/Grafana + App Insights), and blue-green releases via Istio routing.

Repo layout:
```
aks-istio-demo/
├─ infra/
│  ├─ main.bicep
│  └─ parameters.dev.json
├─ app/
│  ├─ src/ (simple Node/Go/Java API)
│  └─ Dockerfile
├─ k8s/
│  ├─ ns.yaml
│  ├─ deployment-v1.yaml
│  ├─ deployment-v2.yaml
│  ├─ service.yaml
│  └─ hpa.yaml
├─ istio/
│  ├─ gateway.yaml
│  ├─ virtualservice.yaml
│  ├─ destinationrule.yaml
│  ├─ peer-auth-strict.yaml
│  └─ telemetry.yaml
└─ azure-pipelines.yaml
```
1) Prereqs (local + Azure)

CLI/tools: az, kubectl, helm, istioctl, docker, kubelogin

Accounts: Azure subscription + Azure DevOps org (or GitHub Actions—DevOps shown below)

Log/monitoring: Create (or re-use) a Log Analytics Workspace and Application Insights (can be connected later)

Log in and set subscription:
```
az login
az account set --subscription "<YOUR-SUBSCRIPTION-ID>"
```

2) Provision infra with Bicep (AKS + ACR, OIDC, Nodepool)

infra/main.bicep:
```
param location string = resourceGroup().location
param aksName string
param acrName string
param nodeCount int = 2
param k8sVersion string = '1.29' // pick a stable supported version

resource acr 'Microsoft.ContainerRegistry/registries@2023-01-01-preview' = {
  name: acrName
  location: location
  sku: { name: 'Standard' }
  properties: { adminUserEnabled: false }
}

resource aks 'Microsoft.ContainerService/managedClusters@2024-01-01' = {
  name: aksName
  location: location
  identity: { type: 'SystemAssigned' }
  properties: {
    dnsPrefix: aksName
    kubernetesVersion: k8sVersion
    oidcIssuerProfile: { enabled: true }
    securityProfile: {
      workloadIdentity: { enabled: true }
    }
    networkProfile: {
      networkPlugin: 'azure'
      loadBalancerSku: 'standard'
    }
    agentPoolProfiles: [
      {
        name: 'system'
        mode: 'System'
        count: nodeCount
        vmSize: 'Standard_DS3_v2'
        osType: 'Linux'
      }
    ]
  }
}

@description('Allow AKS kubelet to pull from ACR')
resource acrAksRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(aks.name, acr.id, 'AcrPullRole')
  scope: acr
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '7f951dda-4ed3-4680-a7ca-43fe172d538d') // AcrPull
    principalId: aks.properties.identityProfile.kubeletidentity.objectId
    principalType: 'ServicePrincipal'
  }
}
```

Deploy:

```
az group create -n rg-aks-istio-demo -l westeurope
az deployment group create -g rg-aks-istio-demo -f infra/main.bicep -p aksName=aks-istio-demo acrName=acr<uniq>
```

Get kubeconfig:
```
az aks get-credentials -g rg-aks-istio-demo -n aks-istio-demo --overwrite-existing
```

3) Bootstrap cluster (namespaces, labels, autoscaling)

Create a workload namespace with auto-inject:
k8s/ns.yaml
```
apiVersion: v1
kind: Namespace
metadata:
  name: app
  labels:
    istio-injection: enabled
```
```
kubectl apply -f k8s/ns.yaml
```

(Optional) Enable cluster autoscaler if needed:

```
az aks nodepool update \
  --resource-group rg-aks-istio-demo \
  --cluster-name aks-istio-demo \
  --name system \
  --enable-cluster-autoscaler --min-count 2 --max-count 5
```
4) Install Istio and set STRICT mTLS

Install Istio (profile “default” is a good baseline):
```
istioctl install --set profile=default -y
```

Enforce mTLS cluster-wide (or namespace-wide). Namespace-wide example:
istio/peer-auth-strict.yaml

```
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: app
spec:
  mtls:
    mode: STRICT
```
```
kubectl apply -f istio/peer-auth-strict.yaml
```
Create a Gateway + VirtualService (HTTP example):
istio/gateway.yaml
```
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: app-gw
  namespace: app
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts: ["*"]
```
istio/virtualservice.yaml (blue-green friendly with weights):
```
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: app-vs
  namespace: app
spec:
  hosts: ["*"]
  gateways: ["app-gw"]
  http:
  - route:
    - destination:
        host: app-svc.app.svc.cluster.local
        subset: v1
      weight: 100
    - destination:
        host: app-svc.app.svc.cluster.local
        subset: v2
      weight: 0
```
istio/destinationrule.yaml
```
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: app-dr
  namespace: app
spec:
  host: app-svc
  subsets:
  - name: v1
    labels: { version: v1 }
  - name: v2
    labels: { version: v2 }
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL
```

Apply:
```
kubectl apply -f istio/gateway.yaml -f istio/virtualservice.yaml -f istio/destinationrule.yaml
```

5) Build a tiny app and containerize

app/Dockerfile:
```
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["node","server.js"]
```
Push to ACR:
```
ACR_NAME=acr<uniq>
az acr login -n $ACR_NAME
docker build -t $ACR_NAME.azurecr.io/app-demo:v1 ./app
docker push $ACR_NAME.azurecr.io/app-demo:v1
```
6) Deploy v1 and v2 (labels power the routing)
```
k8s/deployment-v1.yaml
```
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-v1
  namespace: app
spec:
  replicas: 2
  selector: { matchLabels: { app: app, version: v1 } }
  template:
    metadata:
      labels: { app: app, version: v1 }
    spec:
      containers:
      - name: app
        image: <ACR_LOGIN_SERVER>/app-demo:v1
        ports: [{containerPort: 3000}]
        resources:
          requests: { cpu: "100m", memory: "128Mi" }
          limits: { cpu: "500m", memory: "256Mi" }
---
apiVersion: v1
kind: Service
metadata:
  name: app-svc
  namespace: app
spec:
  selector: { app: app }  # matches both v1 and v2
  ports: [{ port: 80, targetPort: 3000 }]
```
Apply:
```
kubectl apply -f k8s/deployment-v1.yaml
kubectl apply -f k8s/deployment-v2.yaml
```
Blue-green: Edit weights in istio/virtualservice.yaml (e.g., 90/10 → 50/50 → 0/100) and re-apply to shift traffic safely.

7) Observability (choose both or either)

A) Azure Monitor for containers (Container Insights)

If using the classic addon:
```
az aks enable-addons -g rg-aks-istio-demo -n aks-istio-demo -a monitoring --workspace-resource-id "<LAW-RESOURCE-ID>"
```

Validate in Azure Portal: Insights → Workloads/Nodes/Live logs.
B) In-cluster Prometheus + Grafana (Helm)
```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install kube-prom prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```
Expose Grafana via port-forward to start:
```
kubectl -n monitoring port-forward svc/kube-prom-grafana 3001:80
```
Add Istio metrics (they’re scraped by default when using kube-prom stack). You can import Istio dashboards in Grafana.

App Insights (optional but great for demo):

Add SDK to app for traces/requests/dependencies and show end-to-end transaction maps.
8) Security hardening (quick wins to showcase)

mTLS STRICT (done).

Pod Security Standards via AKS (set to baseline/restricted with Azure Policy).

Azure Policy for AKS (deny privileged containers, require approved registries).

Key Vault + CSI driver for secrets (example SecretProviderClass):
```
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: kv-secrets
  namespace: app
spec:
  provider: azure
  parameters:
    usePodIdentity: "false"
    useVMManagedIdentity: "true"
    keyvaultName: "<your-kv>"
    tenantId: "<your-tenant-id>"
    objects: |
      array:
        - |
          objectName: app-secret
          objectType: secret
```

Mount it in the pod as a volume and reference the file/env.

9) CI/CD with Azure DevOps (multi-stage + blue-green)

azure-pipelines.yaml (simplified skeleton):
```
trigger:
  branches: { include: [ main ] }

variables:
  ACR: acr<uniq>.azurecr.io
  IMAGE: $(ACR)/app-demo
  AKS_RG: rg-aks-istio-demo
  AKS_NAME: aks-istio-demo
  K8S_NAMESPACE: app

stages:
- stage: Build
  jobs:
  - job: DockerBuildPush
    pool: { vmImage: 'ubuntu-latest' }
    steps:
    - task: Docker@2
      inputs:
        command: buildAndPush
        repository: $(IMAGE)
        dockerfile: app/Dockerfile
        tags: |
          $(Build.BuildId)

- stage: Deploy_Dev
  dependsOn: Build
  jobs:
  - job: KubeDeploy
    pool: { vmImage: 'ubuntu-latest' }
    steps:
    - task: AzureCLI@2
      inputs:
        azureSubscription: <ServiceConnection>
        scriptType: bash
        scriptLocation: inlineScript
        inlineScript: |
          az aks get-credentials -g $(AKS_RG) -n $(AKS_NAME) --overwrite-existing
          kubectl set image deploy/app-v1 -n $(K8S_NAMESPACE) app=$(IMAGE):$(Build.BuildId) --record=true || true
          # Apply manifests (idempotent)
          kubectl apply -f k8s/deployment-v1.yaml
          kubectl apply -f k8s/service.yaml
          kubectl apply -f istio/destinationrule.yaml
          kubectl apply -f istio/gateway.yaml
          kubectl apply -f istio/virtualservice.yaml
```

Blue-green via pipeline: build v2 image, deploy deployment-v2.yaml, then change weights in virtualservice.yaml (use yq or sed) and re-apply between stages (Dev → QA → Prod).

10) Autoscaling & resilience

HPA (CPU/requests):
k8s/hpa.yaml
```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: app, namespace: app }
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app-v1
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60
```
Istio timeouts/retries in VirtualService to handle transient failures.

PodDisruptionBudget to protect availability during maintenance.
