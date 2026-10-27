# Caché de capas

Responsable: Santiago

Cada instrucción del Dockerfile genera una capa. Docker reutiliza una capa (`CACHED`) si la instrucción y los archivos que usa no cambiaron. Cuando una capa cambia, se invalidan **esa capa y todas las que vienen después**.

## Evidencia de CACHED

Se cambió `Hello` por `Hola` en `app.py` y se reconstruyó con `docker build --progress=plain -t friendlyhello .`:

<img src="https://github.com/user-attachments/assets/7a761c31-37af-43f1-b614-2812ea7eb5ae" width="700" alt="RUN pip install en CACHED"/>

*Figura 1. Al cambiar solo `app.py`, el paso `RUN pip install` sale `CACHED`: las dependencias no se reinstalan porque `requirements.txt` no cambió.*

## Pregunta de discusión: ¿y si `COPY . .` va antes de `pip install`?

Se creó un Dockerfile temporal (no se subió al repositorio) con el orden invertido:

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
# ... resto igual al Dockerfile original
```

Procedimiento para cada orden:
1. `time docker build --no-cache ...`: construcción desde cero.
2. Cambiar el saludo de `app.py` por un texto que nunca había estado en la caché.
3. `time docker build ...`: reconstrucción con caché.

| Orden del Dockerfile | Build `--no-cache` | Rebuild tras cambiar `app.py` | `pip install` en el rebuild |
|---|---|---|---|
| Correcto (requirements → pip → código) | 9.4 s | **3.1 s** | `CACHED` |
| Alternativo (código → pip) | 8.1 s | **9.5 s** | Se vuelve a ejecutar (6.2 s) |

## Análisis

- **Desde cero los dos tardan lo mismo** (8 a 9 s): sin caché, los dos órdenes hacen el mismo trabajo.
- **La diferencia está en el rebuild.** En el orden correcto, la capa de `pip install` solo depende de `requirements.txt`. Al cambiar `app.py` únicamente se rehacen `COPY . .` y `useradd`, y tarda 3.1 s. En el orden alternativo, `COPY . .` incluye `app.py`: cambiar una letra invalida esa capa y arrastra el `pip install` que está debajo, y tarda 9.5 s, unas **3 veces más**.
- **Escala con el proyecto.** Aquí son 3 dependencias y 6 s. En un proyecto real con decenas de librerías, cada cambio de código costaría minutos, en cada build local y en cada ejecución del pipeline de CI.
- **La caché depende del contenido, no del momento.** En un primer intento el saludo se devolvió a `Hello` y todas las capas salieron `CACHED`, incluido `COPY . .`: Docker reconoció un contenido que ya había construido y devolvió la imagen idéntica (mismo digest). Para medir bien hubo que usar un texto nuevo.

**Regla práctica:** ordenar las instrucciones de lo que menos cambia (imagen base, dependencias) a lo que más cambia (código). En el proyecto Java el equivalente es copiar primero el `pom.xml` y descargar las dependencias de Maven, y después copiar `src/`.