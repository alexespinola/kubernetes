# COMO CREAR UN  SECRETO EN KUBERNETES

## Crear un secreto a partir de un archivo
Para crear un secreto en Kubernetes a partir de un archivo, puedes utilizar el siguiente comando `kubectl`:

```bash
kubectl create secret generic nombre-del-secreto --from-file=ruta/al/archivo