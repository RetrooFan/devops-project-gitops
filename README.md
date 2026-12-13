--------------------
```
helm repo add argo https://argoproj.github.io/argo-helm
helm upgrade --install argocd argo/argo-cd --namespace argocd --create-namespace

kubectl apply -f root-app.yaml
```
--------------------
```
kubectl scale deployment -n cert-manager --all --replicas=0
kubectl scale deployment,statefulset -n argocd --all --replicas=0
```
--------------------
