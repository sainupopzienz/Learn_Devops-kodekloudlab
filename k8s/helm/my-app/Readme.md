#create hem folder and initialise a new repo
mkdir -p k8s/helm
helm create k8s/helm/my-app


#clear template initial files
cd templates
rm -rf *
#copy files to helm 
cp ../../../overlays/prod/deployment.yaml ./deployment.yaml
cp ../../../overlays/prod/service.yaml ./service.yaml

Chart.yaml	Chart metadata and version
values.yaml	Configurable values like replicas and image
templates/deployment.yaml	Deployment template
templates/service.yaml	Service template


#Create chart and values.yml

cat > k8s/helm/my-app/Chart.yaml <<'EOF'
apiVersion: v2
name: my-app
description: Helm chart for my-app on Amazon EKS
type: application
version: 0.1.0
appVersion: "1.0.0"
EOF


cat > k8s/helm/my-app/values.yaml <<'EOF'
replicaCount: 2

image:
  repository: 590183746635.dkr.ecr.us-east-1.amazonaws.com/my-app
  tag: 959ca177

service:
  type: ClusterIP
  port: 80
EOF


#Validate the chart
From the repository root:
helm lint k8s/helm/my-app

#Render the chart into normal Kubernetes YAML:
helm template my-app k8s/helm/my-app


#Test changing values without editing templates
#Try:

helm template my-app k8s/helm/my-app --set replicaCount=5


#Argocd Deployment Guide
Two possible scenarios
Scenario 1: Fresh application (nothing deployed yet)

You can directly use ArgoCD:
1. Create Helm chart.
2. Push chart to GitHub.
3. Create ArgoCD Application pointing to k8s/helm/my-app.
4. Click Sync.
5. ArgoCD deploys the application to EKS.
No manual kubectl apply or helm install required.

Scenario 2: Existing application (your current situation)
1. Application already running through Kubernetes YAML.
2. Create Helm chart with equivalent Deployment and Service.
3. Change the existing ArgoCD Application path to the Helm chart.
4. ArgoCD compares the rendered Helm resources with existing EKS resources.
5. Review the Diff.
6. Manually Sync if the resources are compatible.
Understand the difference
Component	Responsibility
Kubernetes YAML	Defines resources
Helm	Packages and templates Kubernetes resources
ArgoCD	Deploys and reconciles resources
EKS	Runs your application
My recommendation for your project: Since your application is already running, don't run helm install or kubectl apply again. Let your existing ArgoCD Application transition from plain YAML to Helm.

This is a good way to learn how GitOps handles an existing application.


Demo:

1. What changes in ArgoCD?
Currently:
source:
  repoURL: https://github.com/sainupopzienz/Learn_Devops-kodekloudlab
  targetRevision: main
  path: k8s/overlays/prod


Change to:
source:
  repoURL: https://github.com/sainupopzienz/Learn_Devops-kodekloudlab
  targetRevision: main
  path: k8s/helm/my-app


You don't need to specify helm: explicitly for a standard Helm chart. ArgoCD detects Chart.yaml automatically.



#Manual Helm deployment
helm install my-app k8s/helm/my-app \
  --namespace myapp \
  --create-namespace

#Rollback if something goes wrong - Commands

#Check release history:
helm history my-app -n myapp


#Rollback to the previous revision:
helm rollback my-app 1 -n myapp


#Uninstall the application
helm uninstall my-app -n myapp


#Helm vs ArgoCD deployment

Task	Helm standalone	ArgoCD + Helm
Read chart	Helm CLI	ArgoCD
Render templates	Helm	Helm internally
Deploy	helm install	ArgoCD Sync
Update	helm upgrade	Git commit + Sync
Rollback	helm rollback	Git revert + Sync
GitOps	Not inherently	Yes
