# Ingress NGINX Controller

To access the Ingress NGINX Controller service in your Minikube cluster, you can use the following command:

```bash 
minikube service ingress-nginx-controller --url -n ingress-nginx
```

NOTE:  - Because you are using a Docker driver on linux, the terminal needs to be open to run it.