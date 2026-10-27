# Compose

Responsable: Mateo

La aplicación necesita Redis para contar visitas. En lugar de levantar cada contenedor a mano, `friendlyhello/docker-compose.yaml` describe los dos servicios y Compose los levanta juntos con `docker compose up -d --build`.

## Archivo

| Elemento | Para qué sirve |
|---|---|
| `web` con `build: .` | Se construye con el Dockerfile de `friendlyhello` y publica el puerto `4000:8000`. |
| `redis` con `image: redis:8.8` | Imagen ya publicada, con versión fija. No publica puertos: solo `web` lo usa, dentro de la red de Compose. |
| Red de Compose | Los servicios se encuentran por su nombre. Por eso `app.py` se conecta a `host="redis"` sin conocer ninguna IP. |
| `healthcheck` con `redis-cli ping` | Docker sabe cuándo Redis está listo para recibir conexiones, no solo cuándo arrancó. |
| `depends_on` con `condition: service_healthy` | `web` arranca solo cuando Redis está `healthy`. Un `depends_on` sin condición únicamente espera a que el contenedor inicie. |
| `./data:/data` y `--appendonly yes` | Redis guarda el contador en la carpeta `data/` del equipo, fuera del contenedor. `data/` está en el `.gitignore`. |

## Evidencias

<img src="https://github.com/user-attachments/assets/20ddb983-8d17-4791-a878-bfebe2d9edfd" width="700" alt="Contador de visitas con Compose"/>

*Figura 1. El contador de visitas aumenta en cada recarga: `web` se comunica con `redis` por el nombre del servicio.*

<img src="https://github.com/user-attachments/assets/1bed6d07-7b37-434c-b8e7-9ea8aa15daed" width="700" alt="docker compose ps"/>

*Figura 2. `docker compose ps`: `redis` en `healthy` y `web` publicado en el puerto 4000.*

## El volumen conserva los datos

Se hicieron 3 visitas (contador en 1, 2 y 3), luego `docker compose down`, que elimina los contenedores y la red, y otra vez `docker compose up -d`. La siguiente visita mostró **4**: el contador no volvió a cero porque los datos de Redis están en el volumen `./data` y no en la capa de escritura del contenedor, que se borró con el `down`.

En la Figura 1 el contador va en 22 porque el volumen conservó también las visitas de las pruebas anteriores, incluidas las del balanceo con Traefik.