kubectl set image deployment/web-proj-268 nginx=nginx:1.17 --record=true
kubectl annotate deployment web-proj-268 version=1.17 --overwrite
kubectl get deployment web-proj-268 -o yaml | grep -A 5 annotations
kubectl rollout status deployment/web-proj-268
kubectl rollout history deployment/web-proj-268
kubectl get deployment -o wide
