# Taller de Docker

Curso: Diseño y Arquitectura de Software, Ingeniería Informática, Universidad de La Sabana.
Profesor: César Augusto Vega Fernández.

## Propósito

Construir imágenes propias aplicando las prácticas que exige una imagen para producción (versiones fijas, capas ordenadas, contexto de construcción limpio, usuario sin privilegios y verificación de salud), pasar de un contenedor a una aplicación de varios servicios con Docker Compose, repartir la carga entre réplicas con Traefik, publicar la imagen en un registro y aplicar todo lo anterior a la aplicación Java del proyecto del curso.

## Integrantes

| Nombre | Correo institucional | Usuario GitHub | Responsabilidad principal |
|---|---|---|---|
| Santiago Escobar | santiagoesga@unisabana.edu.co | DrearSanti | Repositorio, Parte 1 (imágenes propias y caché de capas), imagen en Docker Hub para el ejercicio 2 |
| Mateo Ramírez | mateoraca@unisabana.edu.co | technologybyteo | Parte 2 (Compose y Traefik) y Parte 3 (registros y ejercicios) |
| Antonio Benítez | antonioberu@unisabana.edu.co | antobeni07 | Parte 4 (Dockerfile multi-stage del proyecto) y seguridad (opcional) |

## Repositorio

- Fork del taller: https://github.com/DrearSanti/DYAS-Docker_AMS
- Repositorio original del profesor: https://github.com/CesarAVegaF312/DYAS-Docker
- Imagen de Santiago en Docker Hub: https://hub.docker.com/r/santiesco/friendlyhello (`santiesco/friendlyhello:0.1.0`)

## Contenido del Wiki

- [Imágenes](Imagenes): primer Dockerfile, explicación del Dockerfile de `friendlyhello`, `docker build --check` sin advertencias, contenedor `healthy` y sin root.
- [Caché de capas](Cache-de-capas): evidencia de `CACHED` y comparación de tiempos entre el orden correcto y el alternativo.
- [Compose](Compose): aplicación web con Redis, contador de visitas y `docker compose ps`.
- [Balanceo de carga](Balanceo-de-carga): 5 réplicas detrás de Traefik y dashboard.
- [Registro](Registro): imagen publicada en Docker Hub (y GHCR) y ejercicios de la Parte 3.
- [Proyecto](Proyecto): Dockerfile multi-stage de la aplicación Spring Boot del equipo.
- [Seguridad](Seguridad): escaneo de la imagen del proyecto con Trivy, corrección de los hallazgos y SBOM.
- [Reflexión final](Reflexion-final): respuestas a las cuatro preguntas del taller.

## Estructura del repositorio

```text
hello-world/          Dockerfile, hello
friendlyhello/        app.py, requirements.txt, .dockerignore, Dockerfile,
                      docker-compose.yaml, docker-compose.traefik.yaml,
                      docker-compose.hub.yaml, docker-compose.companero.yaml
.gitignore            excluye data/, .env, __pycache__/, *.pyc y sbom*.json
integrantes.txt       nombres y correos institucionales
```