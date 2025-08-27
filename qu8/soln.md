kubectl run  web-load-5461 --image=nginx:1.17 --labels=tier=web
kubectl get pod --show-labels

