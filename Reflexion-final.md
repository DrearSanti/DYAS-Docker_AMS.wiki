# Reflexión final

Cada pregunta la redacta su responsable y Santiago consolida el texto final.

## 1. ¿Qué diferencia hay entre una imagen y un contenedor? ¿Y entre un volumen y la capa de escritura del contenedor?

Responsable: Santiago

**Imagen y contenedor.** Una imagen es una plantilla **inmutable** formada por capas de solo lectura: el sistema base, las dependencias, el código y los metadatos (`CMD`, `EXPOSE`, `HEALTHCHECK`, `USER`). Un contenedor es una **instancia en ejecución** de esa imagen: un proceso aislado con su propio sistema de archivos, red y hostname. La relación es la de una clase y sus objetos: de `friendlyhello` se pueden lanzar muchos contenedores a la vez (Traefik corre 5 réplicas de la misma imagen) y cada uno tiene su propio hostname, que es el que muestra la página.

**Volumen y capa de escritura.** Al crear un contenedor, Docker agrega sobre las capas de la imagen una **capa de escritura** propia de ese contenedor. Todo lo que el proceso escribe queda ahí, pero esa capa **muere con el contenedor**: con `--rm`, en cuanto se detiene, desaparece. Un **volumen** (o un *bind mount* como `./data:/data`) es almacenamiento que vive **fuera** del contenedor y que Docker monta dentro. Sobrevive a que el contenedor se borre o se recree, y además no hace crecer la imagen. Por eso los datos de Redis van en `data/`: si quedaran en la capa de escritura, el contador volvería a cero en cada `docker compose down`. Y por eso `data/` está en el `.gitignore` y en el `.dockerignore`: son datos de ejecución, no código ni parte de la imagen.

## 2. ¿Por qué el orden de las instrucciones del Dockerfile afecta el tiempo de construcción?

Responsable: Santiago

Cada instrucción genera una capa, y Docker la reutiliza si ni la instrucción ni los archivos que usa cambiaron (lo compara por checksum del contenido, no por fecha). Cuando una capa cambia, Docker invalida **esa capa y todas las siguientes**, aunque las de abajo no tengan nada que ver con el cambio.

Lo medimos en [Caché de capas](Cache-de-capas). Con `COPY requirements.txt` + `pip install` antes de `COPY . .`, cambiar una línea de `app.py` reconstruyó la imagen en **3.1 s** con `pip install` en `CACHED`. Con el orden invertido, el mismo cambio tardó **9.5 s**, porque `COPY . .` invalidó la caché y obligó a reinstalar todas las dependencias. Desde cero los dos órdenes tardaron prácticamente lo mismo, así que la diferencia está únicamente en el aprovechamiento de la caché.

La regla es poner arriba lo que cambia poco (imagen base, dependencias) y abajo lo que cambia mucho (código). En nuestro proyecto Spring Boot pasa lo mismo y con más peso: si el Dockerfile copiara todo `src/` antes de resolver las dependencias de Maven, cada cambio de código descargaría de nuevo todas las librerías. Eso hace más lento cada build local y cada ejecución del pipeline de CI. Por eso el Dockerfile multi-stage del proyecto copia primero el `pom.xml`.

## 3. ¿Por qué 5 réplicas en una sola máquina no dan alta disponibilidad?

Responsable: Mateo

Las 5 réplicas protegen contra la falla de **un proceso**, no contra la falla de **la máquina**. En el paso 6, si una réplica de `web` se cae, Traefik deja de enviarle tráfico (solo usa réplicas `healthy`) y las otras 4 siguen atendiendo. Pero las 5 réplicas, Traefik y Redis corren en el mismo equipo y el mismo Docker Desktop: si se apaga el portátil, se reinicia Docker o se llena el disco, caen todas a la vez.

Además hay dos puntos únicos de falla aunque la máquina siga encendida: **Traefik** es un solo contenedor (si falla, nadie recibe tráfico aunque las 5 réplicas estén sanas) y **Redis** también (si falla, las 5 réplicas pierden el contador al mismo tiempo, porque todas dependen de él).

Escalar en una sola máquina sí sirve para repartir carga y para reemplazar una réplica sin cortar el servicio, pero la alta disponibilidad exige **redundancia en hardware independiente**: réplicas repartidas en varios nodos con un orquestador (como Kubernetes) que las reprograme si un nodo cae, un balanceador también redundante y una base de datos replicada. En nuestro proyecto pasaría lo mismo: varias instancias de la aplicación Spring Boot en un solo servidor no evitan que una caída del servidor o de su base de datos deje el sistema fuera de servicio.
## 4. ¿Qué riesgos de seguridad tiene una imagen que corre como `root` o que incluye herramientas de compilación?

Responsable: Antonio

_(Pendiente)_