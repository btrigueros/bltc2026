Ejercicio 01: Dockerfile
🚀 Guía de Inicio Rápido
Sigue estos pasos en tu terminal para construir y desplegar tu imagen.

1. Construir la Imagen
Desde la raíz del proyecto (donde está tu Dockerfile e index.html), ejecuta:

docker build -t my-app .
podman build -t my-app .
2. Ejecuta el contenedor
docker run -d --name my-app -p 8080:80 my-app
podman run -d --name my-app -p 8080:80 my-app
3. Ver el resultado
Ingresa en tu navegador a http://localhost:8080
