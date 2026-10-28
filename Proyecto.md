# Proyecto: Pet Finder en contenedores

Responsable: Antonio

Entorno: Windows 11, PowerShell, Docker Desktop 4.97.0 con WSL 2 (Engine 29.9.2, `linux/amd64`).

## El proyecto

- Repositorio: https://github.com/DrearSanti/pet-finder-dyas
- Aplicación: Pet Finder, Spring Boot 4.1.1 con Java 17 y Maven (wrapper 3.9.16), arquitectura hexagonal.
- Cambios de la Parte 4, integrados a `main` con los Pull Requests [#31](https://github.com/DrearSanti/pet-finder-dyas/pull/31) y [#32](https://github.com/DrearSanti/pet-finder-dyas/pull/32):

| Commit | Qué cambia |
|---|---|
| [`8eb98ba`](https://github.com/DrearSanti/pet-finder-dyas/commit/8eb98ba) | Activa las *probes* de Actuator (`/actuator/health/readiness`) para el `HEALTHCHECK` |
| [`d6b19d8`](https://github.com/DrearSanti/pet-finder-dyas/commit/d6b19d8) | `Dockerfile` multi-stage y `.dockerignore` |
| [`8c9e14f`](https://github.com/DrearSanti/pet-finder-dyas/commit/8c9e14f) | Driver de PostgreSQL en el `pom.xml` |
| [`a41ec66`](https://github.com/DrearSanti/pet-finder-dyas/commit/a41ec66) | `docker-compose.yml` con la aplicación y PostgreSQL, y `.env.example` |
| [`2d624c0`](https://github.com/DrearSanti/pet-finder-dyas/commit/2d624c0) | Versiones corregidas de Tomcat y Jackson (ver [Seguridad](Seguridad)) |

Antes de tocar nada, `./mvnw clean verify` dio **BUILD SUCCESS** (227 pruebas unitarias y 24 de integración). Se repitió después de cada cambio y siguió en verde.

## Dockerfile multi-stage

```dockerfile
# syntax=docker/dockerfile:1

# ---------- Etapa 1: compilar el .jar con Maven ----------
FROM maven:3.9.16-eclipse-temurin-17-noble AS build
WORKDIR /src
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q dependency:go-offline
COPY src ./src
ARG PETFINDER_CLAVE_CARTO=""
RUN if [ -n "$PETFINDER_CLAVE_CARTO" ]; then ... > src/main/resources/static/js/config-local.js; fi
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q package -DskipTests \
 && cp target/pet-finder.jar /app.jar

# ---------- Etapa 2: imagen final solo con el JRE y el .jar ----------
FROM eclipse-temurin:17.0.20.1_1-jre-noble
ENV TZ=America/Bogota
RUN groupadd --system app && useradd --system --gid app --no-create-home app
WORKDIR /app
COPY --from=build --chown=app:app /app.jar app.jar
USER app
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=60s --retries=5 \
  CMD curl -fsS "http://localhost:${PORT:-8080}/actuator/health/readiness" || exit 1
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "/app/app.jar"]
```

El archivo completo, con comentarios, está en el [repositorio del proyecto](https://github.com/DrearSanti/pet-finder-dyas/blob/main/Dockerfile).

| Elemento | Por qué |
|---|---|
| Dos `FROM` (`AS build` y la imagen final) | La primera etapa tiene JDK, Maven y el código fuente. La imagen final empieza desde cero con solo el JRE y copia únicamente el `.jar` con `COPY --from=build`. Maven, el compilador, el código y el repositorio local de dependencias no llegan a producción. |
| Java 17 y no 21 | El README usa Java 21, pero el `pom.xml` del proyecto declara `java.version=17`. Se usaron las imágenes equivalentes de Temurin 17. |
| Etiquetas completas (`17.0.20.1_1-jre-noble`) | Una etiqueta como `17-jre` cambia de contenido con cada parche: el mismo Dockerfile produciría imágenes distintas según el día. Con la etiqueta completa la imagen es reproducible. |
| Variantes `-noble` (Ubuntu 24.04) | Traen `curl` para el `HEALTHCHECK`. Las `-alpine` no lo traen. |
| `COPY pom.xml` antes de `COPY src` | Las dependencias se descargan en su propia capa. Al cambiar código se reutiliza: en la primera construcción ese paso tardó 108 s y en las siguientes salió en caché. |
| `--mount=type=cache,target=/root/.m2` | Caché de BuildKit para el repositorio de Maven entre *builds*. No queda dentro de la imagen. |
| `-DskipTests` | Las pruebas ya corrieron con `./mvnw verify`. Repetirlas dentro del *build* duplicaría el tiempo sin aportar nada. |
| `ARG PETFINDER_CLAVE_CARTO` | Se conservó del Dockerfile anterior del proyecto: la clave opcional del mapa entra por `--build-arg` y nunca se guarda en el repositorio. |
| `ENV TZ=America/Bogota` | Se conservó del Dockerfile anterior: las fechas del servidor salen en hora de Colombia. |
| `USER app` | El proceso no corre como root. Si alguien compromete la aplicación, no tiene privilegios de administrador dentro del contenedor. |
| `HEALTHCHECK` a `/actuator/health/readiness` | Dice si la aplicación está lista para recibir peticiones. A diferencia de `/actuator/health`, no depende de la base de datos: si la base de datos falla, Docker no reinicia la aplicación sin necesidad. Usa `${PORT:-8080}` porque Render define su propio puerto. |
| `-XX:MaxRAMPercentage=75` | La JVM respeta el límite de memoria del contenedor y deja el 25 % para lo que usa fuera del *heap*. |

El `.dockerignore` deja fuera del contexto de construcción `target/`, `.git/`, `.env`, `.env.*`, `*.md`, `docker-compose*.yml`, `blueprints/`, `docs/`, `perf/` y la clave local de CARTO.

## Construcción y ejecución

```text
> docker build --check .
Check complete, no warnings found.

> docker build -t proyecto:dev .
> docker images proyecto
IMAGE          ID             DISK USAGE   CONTENT SIZE
proyecto:dev   281d18fd9cad        552MB          179MB
```

La imagen final pesa **179 MB** de contenido: solo el JRE y el `.jar`.

```text
docker run -d --rm --name pf -p 8080:8080 proyecto:dev
```

![docker ps con el contenedor healthy](images/proyecto-docker-ps-healthy.png)

*Figura 1. `docker ps`: el contenedor `pf` queda `(healthy)` gracias al `HEALTHCHECK` sobre readiness.*

![docker exec pf id](images/proyecto-docker-exec-id.png)

*Figura 2. `docker exec pf id`: el proceso corre como `app` (uid 999), no como root.*

![Pet Finder en localhost:8080](images/proyecto-app-docker-run.jpg)

*Figura 3. Pet Finder respondiendo en `http://localhost:8080` desde el contenedor, con los casos de ejemplo.*

## Compose con la base de datos

Pet Finder usa H2 en memoria. Para la Parte 4 se agregó PostgreSQL como servicio aparte: el driver entra al `pom.xml` con `scope runtime` y la conexión llega por variables de entorno. Sin esas variables la aplicación sigue en H2, así que las pruebas y el despliegue en Render no cambian.

```yaml
name: pet-finder

services:
  app:
    build: .
    image: proyecto:dev
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/${POSTGRES_DB:-petfinder}
      SPRING_DATASOURCE_USERNAME: ${POSTGRES_USER:?Defina POSTGRES_USER (ver .env.example)}
      SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD:?Defina POSTGRES_PASSWORD (ver .env.example)}
      SPRING_JPA_HIBERNATE_DDL_AUTO: create
      SPRING_H2_CONSOLE_ENABLED: "false"
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY:-}
      PETFINDER_IA_MODELO: ${PETFINDER_IA_MODELO:-claude-sonnet-5}
      PETFINDER_IA_TOPE_DIARIO: ${PETFINDER_IA_TOPE_DIARIO:-200}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:18.6-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-petfinder}
      POSTGRES_USER: ${POSTGRES_USER:?Defina POSTGRES_USER (ver .env.example)}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Defina POSTGRES_PASSWORD (ver .env.example)}
    volumes:
      - datos-db:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

volumes:
  datos-db:
```

| Elemento | Por qué |
|---|---|
| `.env` y `.env.example` | Las claves van en `.env`, que está en el `.gitignore` y en el `.dockerignore`: nunca llega al repositorio ni a la imagen. `.env.example` sí se sube y documenta qué variables hacen falta. Se agregaron las de PostgreSQL a las que ya tenía el proyecto (Anthropic y `PORT`). |
| `${POSTGRES_USER:?mensaje}` | Variable obligatoria: si falta, Compose se detiene con ese mensaje en lugar de arrancar con un usuario vacío. |
| `${POSTGRES_DB:-petfinder}` | Valor por defecto, solo para lo que no es secreto. |
| `db:5432` | Dentro de la red de Compose cada servicio se encuentra por su nombre. `localhost` dentro del contenedor de la aplicación es la propia aplicación, no la base de datos. |
| `depends_on` con `service_healthy` | La aplicación arranca cuando PostgreSQL responde a `pg_isready`, no apenas se crea su contenedor. En la ejecución, `db` quedó `Healthy` a los 6,3 s y solo entonces arrancó `app`. |
| `$${POSTGRES_USER}` | El `$$` evita que Compose reemplace la variable: la expande el contenedor de PostgreSQL al ejecutar el *healthcheck*. |
| `SPRING_JPA_HIBERNATE_DDL_AUTO: create` | Ver la limitación de abajo. |

```text
cp .env.example .env
docker compose up -d --build
docker compose ps
```

![docker compose ps con app y db healthy](images/proyecto-compose-ps-healthy.png)

*Figura 4. `docker compose ps`: `app` y `db` en estado `(healthy)`.*

![Log de la aplicación con la URL de PostgreSQL](images/proyecto-jdbc-url-postgres.png)

*Figura 5. El log de la aplicación confirma que usa PostgreSQL (`jdbc:postgresql://db:5432/petfinder`) y no H2.*

![Pet Finder con PostgreSQL](images/proyecto-app-compose-postgres.jpg)

*Figura 6. Pet Finder respondiendo en `http://localhost:8080` con la base de datos PostgreSQL de Compose.*

`git status` confirmó que `.env` no aparece entre los archivos para subir.

### Limitación conocida

El generador de identificadores de los reportes (`PF-001`, `PF-002`, ...) es un contador en memoria que vuelve a empezar cada vez que arranca la aplicación. Con H2 en memoria no importaba, porque la base de datos también se borra al reiniciar. Con PostgreSQL y un volumen los datos sí sobreviven: al reiniciar, la aplicación volvería a generar `PF-001` y pisaría reportes ya guardados.

Por eso el Compose usa `ddl-auto=create`: las tablas se recrean en cada arranque de la aplicación y se mantiene el comportamiento actual (los datos duran mientras la aplicación está arriba). Para tener persistencia real entre reinicios falta que el generador arranque después del último identificador guardado. Ese cambio toca el dominio y el puerto del repositorio, así que queda como tarea pendiente del equipo del proyecto.
