helm repo add jetstack https://charts.jetstack.io
helm upgrade --install cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace --set crds.enabled=true

helm repo add argo https://argoproj.github.io/argo-helm
helm upgrade --install argocd argo/argo-cd --namespace argocd --create-namespace

kubectl apply -f cert-manager/ -f mongodb/ -f mongo-express/

--------------------

kubectl scale deployment -n cert-manager --all --replicas=0
kubectl scale deployment,statefulset -n argocd --all --replicas=0

--------------------
