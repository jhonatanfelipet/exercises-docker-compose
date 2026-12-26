# Containerized Development Environment

## English
For this exercise, I used Docker Compose to run a web application and its supporting services in separate containers. This avoids installing the database and cache directly on the development machine and makes the environment easier to start consistently.

- The frontend serves the user interface, while the backend handles API requests.
- PostgreSQL stores application data, and Redis provides a cache for the backend.
- Nginx acts as a reverse proxy: it serves the frontend at `/` and forwards requests under `/api/` to the backend.

Nginx is the entry point exposed on `http://localhost:8000`. The backend reaches PostgreSQL and Redis through their Compose service names. To start the environment, run `docker compose up` from the directory containing the Compose file.

## Español
Para este ejercicio, utilicé Docker Compose para ejecutar una aplicación web y los servicios que necesita en contenedores separados. Así no es necesario instalar la base de datos ni la caché directamente en el equipo de desarrollo, y el entorno se puede iniciar de forma consistente.

- El frontend sirve la interfaz y el backend procesa las solicitudes de la API.
- PostgreSQL almacena los datos de la aplicación y Redis proporciona una caché para el backend.
- Nginx funciona como proxy inverso: sirve el frontend en `/` y reenvía las solicitudes bajo `/api/` al backend.

Nginx es el punto de entrada, disponible en `http://localhost:8000`. El backend se conecta a PostgreSQL y Redis usando los nombres de sus servicios de Compose. Para iniciar el entorno, ejecuta `docker compose up` desde el directorio que contiene el archivo Compose.