# Imágenes propias

Responsable: Santiago

Entorno: Windows 11, Git Bash, Docker Desktop 4.90.0 con WSL 2 (Engine 29.7.2, `linux/amd64`).

## Paso 1: Mi primer Dockerfile

```dockerfile
FROM busybox:1.37
COPY hello /
RUN cat /hello
```

| Directiva | Qué hace |
|---|---|
| `FROM busybox:1.37` | Parte de una imagen mínima con utilidades básicas de Linux. La versión es fija para que el resultado no cambie con el tiempo. |
| `COPY hello /` | Copia el archivo `hello` del *build context* (la carpeta que se pasa a `docker build` con el `.`) a la raíz de la imagen. |
| `RUN cat /hello` | Ejecuta `cat` **durante la construcción**. A diferencia de `CMD`, no se ejecuta al iniciar el contenedor. |

BuildKit oculta por defecto lo que imprime `RUN`, por eso se construye con `--progress=plain`:

<img src="https://github.com/user-attachments/assets/00061e69-2f29-4457-b9fc-a30a18252c8a" width="700" alt="Build de helloapp mostrando hello"/>

*Figura 1. `docker build --progress=plain -t helloapp:v1 .`: el paso `[3/3] RUN cat /hello` imprime `hello`.*

<img src="https://github.com/user-attachments/assets/3d1252a5-af40-4180-8892-4d7bde34b733" width="700" alt="docker images helloapp"/>

*Figura 2. `docker images helloapp`: la imagen `helloapp:v1` quedó guardada localmente.*

## Paso 2: El Dockerfile de friendlyhello

Aplicación Flask que cuenta visitas en Redis. Se crearon 4 archivos: `app.py` (en UTF-8), `requirements.txt`, `.dockerignore` y `Dockerfile`.

```dockerfile
# Imagen base oficial de Python, con versión fija
FROM python:3.14-slim

# Directorio de trabajo dentro de la imagen
WORKDIR /app

# Primero solo las dependencias: esta capa se reutiliza mientras requirements.txt no cambie
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Después el código de la aplicación
COPY . .

# Usuario sin privilegios para ejecutar la aplicación
RUN useradd --system --no-create-home app
USER app

# Variable de entorno y puerto de la aplicación
ENV NAME=World
EXPOSE 8000

# Docker marca el contenedor como "unhealthy" si la aplicación deja de responder
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --start-interval=2s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)"

# Servidor de producción (gunicorn) en lugar del servidor de desarrollo de Flask
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

| Instrucción | Qué hace y por qué |
|---|---|
| `FROM python:3.14-slim` | Imagen base con Python. La variante `slim` es un Debian recortado: pesa menos y trae menos paquetes con posibles vulnerabilidades. Versión fija para que la imagen sea reproducible. |
| `WORKDIR /app` | Crea `/app` y la deja como directorio de trabajo para las instrucciones siguientes y para el contenedor. |
| `COPY requirements.txt .` + `RUN pip install` | Se instalan las dependencias **antes** de copiar el código. Como cada instrucción es una capa y Docker reutiliza las capas cuyo contenido no cambió, al modificar `app.py` esta capa sale `CACHED` y no se reinstala nada (ver [Caché de capas](Cache-de-capas)). `--no-cache-dir` evita guardar los instaladores de pip dentro de la imagen. |
| `COPY . .` | Copia el resto del *build context*. Va después porque el código cambia mucho más seguido que las dependencias. |
| `RUN useradd ...` + `USER app` | Crea un usuario de sistema sin privilegios y ejecuta la aplicación con él. Si alguien compromete la aplicación, queda con permisos mínimos dentro del contenedor. Va después de `pip install` porque instalar paquetes sí requiere root. |
| `ENV NAME=World` | Variable de entorno que lee `app.py`. Se usa la forma `clave=valor`; la forma antigua `ENV NAME World` genera la advertencia `LegacyKeyValueFormat`. |
| `EXPOSE 8000` | Solo **documenta** el puerto; no lo publica. Se usa 8000 porque en Linux los puertos menores a 1024 son privilegiados y el usuario `app` no puede abrirlos. |
| `HEALTHCHECK` | Docker consulta `/health` periódicamente. `--start-period` da margen al arranque, `--start-interval=2s` acelera las comprobaciones mientras arranca y `--retries=3` marca `unhealthy` tras 3 fallos seguidos. Usa Python porque la imagen `slim` no trae `curl`, y consulta `/health` porque esa ruta no depende de Redis. |
| `CMD [...]` | Se ejecuta al iniciar el contenedor. **gunicorn** es un servidor WSGI de producción (el servidor de Flask es solo para desarrollo). `0.0.0.0` escucha en todas las interfaces para recibir tráfico desde fuera del contenedor, y la forma JSON hace que gunicorn sea el proceso PID 1 y reciba las señales de parada. |

**`.dockerignore`**: define lo que **no** se envía al *build context*. Sin él, `COPY . .` metería en la imagen los datos de Redis (`data/`), los archivos de Compose, `.git` y cachés de Python. Además el build es más rápido porque se transfiere menos.

```text
data/
docker-compose*.yaml
Dockerfile
.dockerignore
.git
__pycache__/
*.pyc
```

**`requirements.txt`**: dependencias con versión fija (`==`) para que la imagen se construya igual hoy y dentro de un año.

```text
Flask==3.1.3
redis==8.1.0
gunicorn==26.2.0
```

## Paso 3: Construir y ejecutar

Antes de construir, Docker revisa el Dockerfile en busca de malas prácticas:

<img src="https://github.com/user-attachments/assets/2b23ca11-218d-4b1f-b754-41a2854a959f" width="700" alt="docker build --check sin advertencias"/>  

*Figura 3. `docker build --check --progress=plain .`: "Check complete, no warnings found."*

Construcción y ejecución publicando el puerto 8000 del contenedor en el 4000 del equipo:

```bash
docker build -t friendlyhello .
docker run --rm -p 4000:8000 friendlyhello
```

<img src="https://github.com/user-attachments/assets/c5f6c8a7-c510-4fe5-b00b-f2308d9f85e6" width="700" alt="Página en localhost:4000"/>

*Figura 4. http://localhost:4000: la aplicación responde con el hostname del contenedor. "cannot connect to Redis" es lo esperado, porque Redis se agrega en la Parte 2.*

<img src="https://github.com/user-attachments/assets/968eae59-f648-4e45-963c-36bfd5984a79" width="700" alt="docker ps con estado healthy"/>

*Figura 5. `docker ps`: el contenedor aparece `(healthy)` y el puerto `0.0.0.0:4000->8000/tcp` está publicado.*

<img src="https://github.com/user-attachments/assets/39a9cac5-dd90-483b-a860-6522ad9655dc" width="700" alt="docker exec id con usuario app"/>

*Figura 6. `docker exec <ID> id`: la aplicación corre como `uid=999(app)`, no como root (`uid=0`).*

### EXPOSE frente a `-p 4000:8000`

`EXPOSE` es documentación dentro de la imagen. `-p 4000:8000` es lo que realmente publica el puerto: lo que llega al 4000 del equipo se redirige al 8000 del contenedor. Sin `-p` el navegador no puede entrar, aunque exista el `EXPOSE`.

### Observación: aviso del servidor de control de gunicorn

Al arrancar, gunicorn 26 registra `Control server error: [Errno 13] Permission denied: '/home/app'`. Las versiones recientes de gunicorn incluyen un servidor de control opcional que crea su socket en el directorio personal del usuario. Como el usuario se creó con `--no-create-home`, `/home/app` no existe y `app` no tiene permiso para crearlo. Solo falla esa función administrativa: los workers arrancan, la página responde y el contenedor queda `healthy`. Es un efecto visible del principio de mínimo privilegio, y se dejó el Dockerfile igual al del taller.