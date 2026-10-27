# Registro

Responsable: Mateo

La imagen `friendlyhello` se publicó en Docker Hub para que cualquiera la descargue sin construirla: https://hub.docker.com/r/trcmateo/friendlyhello

## Publicación con versión y `latest`

Se inició sesión con un **Personal Access Token** de Docker Hub (permiso Read & Write, vencimiento de 30 días), no con la contraseña:

    docker login -u trcmateo

La imagen se construyó y publicó con dos etiquetas en un solo paso:

    docker buildx build --platform linux/amd64,linux/arm64 \
      -t trcmateo/friendlyhello:0.1.0 -t trcmateo/friendlyhello:latest --push .

- `0.1.0` es una versión fija: siempre apunta a esta misma imagen.
- `latest` apunta a la versión más reciente. En la próxima publicación (`0.2.0`), `latest` se moverá a esa versión y `0.1.0` seguirá disponible sin cambios.
- Por eso en los archivos de Compose se usa `0.1.0` y no `latest`: el resultado no cambia sin aviso.

<img width="2000" height="1170" alt="1-dockerhub-tags" src="https://github.com/user-attachments/assets/861553a1-b445-4a79-b47e-c5fc6985db89" />
*Figura 1. Docker Hub: las etiquetas `latest` y `0.1.0` tienen los mismos digests (`5ad2920afe86` para amd64 y `934513ee4f7c` para arm64), es decir, son la misma imagen.*

## Imagen multi-arquitectura

El equipo usa dos arquitecturas: Mateo trabaja en un Mac con Apple Silicon (`arm64`) y Santiago y Antonio en Windows (`amd64`). Un `docker build` normal en el Mac produce una imagen solo `arm64`, y en Windows fallaría con `no matching manifest for linux/amd64`. Con `docker buildx build --platform linux/amd64,linux/arm64` se publica una sola etiqueta que contiene las dos variantes, y Docker descarga automáticamente la que corresponde a cada equipo (Figura 1, columna OS/ARCH).

## Ejercicio 1: usar la imagen publicada

`friendlyhello/docker-compose.hub.yaml` es igual al `docker-compose.yaml` del paso 5, pero el servicio `web` usa `image: trcmateo/friendlyhello:0.1.0` en lugar de `build: .`: Compose descarga la imagen de Docker Hub en vez de construirla. Se dejó en un archivo aparte para no modificar el Compose del paso 5.

<img width="2000" height="140" alt="2-ejercicio1-compose-ps" src="https://github.com/user-attachments/assets/eed836da-3c1d-4d85-9502-f1890bac17af" />
*Figura 2. `docker compose ps`: el servicio `web` corre desde la imagen publicada `trcmateo/friendlyhello:0.1.0`.*

<img width="2000" height="320" alt="3-ejercicio1-pagina" src="https://github.com/user-attachments/assets/de4ec9b5-2b30-4d46-96b1-93ed92753928" />
*Figura 3. La aplicación responde con la imagen descargada de Docker Hub y el contador sigue funcionando con Redis.*

## Ejercicio 2: usar la imagen de un compañero

`friendlyhello/docker-compose.companero.yaml` usa la imagen que publicó Santiago: `santiesco/friendlyhello:0.1.0`. Esa imagen solo existe para `amd64`, así que el archivo incluye `platform: linux/amd64` y en el Mac corre emulada por Docker Desktop. Es el caso contrario al de la sección anterior y muestra por qué conviene publicar imágenes multi-arquitectura.

<img width="2000" height="371" alt="4-ejercicio2-compose-ps" src="https://github.com/user-attachments/assets/5337761c-4faa-43b1-b126-a862b71e510f" />
*Figura 4. `docker compose ps`: el servicio `web` corre desde la imagen de Santiago, `santiesco/friendlyhello:0.1.0`.*

<img width="2000" height="320" alt="5-ejercicio2-pagina" src="https://github.com/user-attachments/assets/8f01744a-0b43-4426-9dac-3d7d0297aa19" />
*Figura 5. La aplicación funciona con la imagen de un compañero, sin construir nada en local.*

## Seguridad del registro

- Se usó un Personal Access Token con vencimiento corto en lugar de la contraseña. Si se filtra, se revoca sin cambiar la contraseña de la cuenta.
- Docker Desktop guarda la credencial en el llavero de macOS, no en texto plano en `~/.docker/config.json`.
- En un pipeline de GitHub Actions no se usaría un token personal sino el `GITHUB_TOKEN` del workflow (para GHCR) o un secreto del repositorio.