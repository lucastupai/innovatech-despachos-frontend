# Innovatech - Frontend Despachos

Frontend desarrollado en React para visualizar y gestionar órdenes de despacho del sistema Innovatech.

## Tecnologías utilizadas

- React
- Vite
- Axios
- Docker
- Nginx
- Amazon ECR
- Amazon ECS Fargate
- CloudWatch Logs

## Funcionalidades principales

- Visualización del dashboard de despachos.
- Consulta de órdenes de compra.
- Revisión de órdenes de despacho.
- Visualización de datos obtenidos desde el backend.
- Comunicación con backend desplegado en AWS ECS.

## Ejecución local

Instalar dependencias:

npm install

Levantar el proyecto:

npm run dev

El frontend se ejecuta normalmente en:

http://localhost:5173

## Docker

Construir imagen Docker:

docker build -t innovatech-despachos-frontend .

Ejecutar contenedor:

docker run -p 8080:80 innovatech-despachos-frontend

El frontend queda disponible en:

http://localhost:8080

## Despliegue en AWS

La imagen Docker del frontend fue subida a Amazon ECR y desplegada como servicio en Amazon ECS Fargate.

El frontend consume el backend desplegado en AWS mediante la API REST de despachos.

## Evidencias del despliegue

- Imagen Docker creada localmente.
- Imagen subida a Amazon ECR.
- Servicio frontend desplegado en Amazon ECS Fargate.
- Acceso público mediante IP pública.
- Comunicación Frontend hacia Backend.
- Logs disponibles en Amazon CloudWatch.
- Autoscaling configurado entre 1 y 3 tareas.
