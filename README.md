# Kubernetes Curso - Recursos y ejemplos
Este repositorio contiene varios ejemplos y recursos relacionados con Kubernetes.

### NOTAS: minikube context 
Si tu red corporativa tiene un proxy/firewall que intercepta las conexiones HTTPS y presenta un certificado diferente. Minikube no confía en ese certificado.

Solución aplicada:
```bash
# 1. Descargar la imagen en tu host (que sí tiene los certificados)
docker pull nginx:alpine

# 2. Cargar la imagen directamente a minikube
minikube image load nginx:alpine
```

Para el futuro, en el contxto de minikube, cada vez que necesites una imagen nueva, usa este método:
```bash
docker pull <imagen>
minikube image load <imagen>
```