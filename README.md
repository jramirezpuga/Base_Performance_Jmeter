cat <<EOF > README.md
# Base Performance API (FastAPI + Docker)

Este proyecto es una arquitectura base diseñada para pruebas de alta carga y rendimiento, optimizada para entornos de microservicios.

## Visión del Proyecto
Desarrollado bajo una mentalidad de **dueño de sí**, este repositorio sirve como sustento técnico para validaciones de performance utilizando **JMeter** y despliegues inmutables con **Docker**.

## Tecnologías Utilizadas
* **Backend:** Python 3.11 con [FastAPI](https://fastapi.tiangolo.com/)
* **Infraestructura:** [Docker](https://www.docker.com/) (Optimizado para Mac M2/Apple Silicon)
* **Base de Datos:** SQLite (Persistencia local para auditoría)
* **Performance:** JMeter para pruebas de estrés de 100+ VUs

## Cómo Ejecutar (Quick Start)

### 1. Construir la Imagen
\`\`\`bash
docker build -t mi-api-millonaria .
\`\`\`

### 2. Levantar el Contenedor
\`\`\`bash
docker run -d -p 8000:8000 --name api-performance mi-api-millonaria
\`\`\`

## Pruebas de Performance
El proyecto incluye configuración para validar:
1. **Escritura concurrente:** Pruebas de inserción de usuarios con JMeter.
2. **Latencia en Contenedores:** Medición de respuesta bajo carga en Docker.
3. **Auditoría:** Acceso interno al contenedor para validar el crecimiento de la DB (\`test.db\`).

---
*Este proyecto es parte de un plan de estudio enfocado en Arquitectura, Visión y Libertad Financiera.*
EOF
