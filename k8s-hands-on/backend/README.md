# Backend Service

- cd to backend folder
- run `kubectl apply -f backend.yaml`

# fordward port 8000 to the backend service

- run `kubectl port-forward svc/backend-k8s-hands-on 8000:80`
- open browser at `http://localhost:8000`