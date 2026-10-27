# Balanceo de carga

Responsable: Mateo

`friendlyhello/docker-compose.traefik.yaml` ejecuta **5 réplicas** de `web` detrás de **Traefik**, que reparte las peticiones entre ellas. Se levantó con:

    docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5

## Diferencias con el Compose anterior

- `web` **ya no publica puertos**: solo Traefik recibe tráfico desde fuera (puerto 4000 para la aplicación y 8080 para el dashboard). Si cada réplica publicara el 4000, chocarían entre sí.
- Traefik lee las **etiquetas** (`labels`) de los contenedores para saber a cuáles enviar tráfico (`traefik.enable=true`), con qué regla (`Host(localhost)`) y en qué puerto escucha la aplicación (`8000`).
- Traefik solo envía tráfico a réplicas en estado `healthy`. Por eso importa el `HEALTHCHECK` del Dockerfile.
- Traefik descubre los contenedores leyendo `/var/run/docker.sock`.

## Evidencias: 3 réplicas distintas atendiendo

<img width="2000" height="360" alt="1-hostname-db979732e5eb" src="https://github.com/user-attachments/assets/f12ecdc3-616e-40fa-be3d-fb4f22647cfc" />
*Figura 1. Petición atendida por `db979732e5eb` (friendlyhello-web-5).*

<img width="2000" height="360" alt="2-hostname-b20c35f72b6a" src="https://github.com/user-attachments/assets/cf5c48cb-4f6f-453f-87ce-4ab99fd7f7b8" />
*Figura 2. La siguiente recarga la atiende `b20c35f72b6a` (friendlyhello-web-2).*

<img width="2000" height="360" alt="3-hostname-8bad5ea1007e" src="https://github.com/user-attachments/assets/45d90937-08de-4b07-a15b-8f22e75eea10" />
*Figura 3. Otra recarga, atendida por `8bad5ea1007e` (friendlyhello-web-4).*

<img width="2000" height="614" alt="4-docker-ps" src="https://github.com/user-attachments/assets/d8c57260-dd44-4c12-9d93-fba1e8a636e7" />
*Figura 4. `docker ps`: las 5 réplicas en `healthy`. El hostname que muestra la página es el `CONTAINER ID` de cada réplica.*

| Hostname en la página | Contenedor |
|---|---|
| `db979732e5eb` | friendlyhello-web-5 |
| `b20c35f72b6a` | friendlyhello-web-2 |
| `8bad5ea1007e` | friendlyhello-web-4 |

El contador siguió aumentando entre réplicas (17, 18 y 21) porque las 5 comparten el mismo Redis.
<img width="2000" height="900" alt="5-dashboard-traefik" src="https://github.com/user-attachments/assets/eef83898-28e3-440a-98b2-8e6f540f7b81" />
*Figura 5. Dashboard de Traefik (http://localhost:8080): el servicio `web@docker` es un `loadbalancer` con 5 servidores.*

## Observaciones

- Hay que usar `http://localhost:4000`. Con `http://127.0.0.1:4000` Traefik responde `404 page not found`, porque la regla del router es `Host(localhost)`.
- `--api.insecure=true` deja el dashboard sin autenticación, y montar `docker.sock` le da a Traefik control sobre Docker. Las dos cosas solo son aceptables en un entorno local de pruebas.