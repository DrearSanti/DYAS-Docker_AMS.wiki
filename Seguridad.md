# Seguridad de la imagen

Responsable: Antonio

Escaneo de la imagen del [Proyecto](Proyecto) (`proyecto:dev`, Pet Finder con Spring Boot 4.1.1) con [Trivy](https://trivy.dev/) 0.76.0, con versión fija como cualquier otra imagen.

## Escaneo de vulnerabilidades

```text
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache aquasec/trivy:0.76.0 image --scanners vuln --severity HIGH,CRITICAL proyecto:dev
```

El volumen `trivy-cache` guarda la base de vulnerabilidades entre ejecuciones. La primera vez Trivy descarga casi 1 GB (la base de Java) y el escaneo se pasó del tiempo límite por defecto (5 minutos). Con la base ya guardada, el escaneo tarda segundos.

### Resultado inicial: 14 hallazgos

```text
Report Summary

┌─────────────────────────────┬────────┬─────────────────┐
│           Target            │  Type  │ Vulnerabilities │
├─────────────────────────────┼────────┼─────────────────┤
│ proyecto:dev (ubuntu 24.04) │ ubuntu │        0        │
├─────────────────────────────┼────────┼─────────────────┤
│ app/app.jar                 │  jar   │       14        │
└─────────────────────────────┴────────┴─────────────────┘

Java (jar)
==========
Total: 14 (HIGH: 10, CRITICAL: 4)
```

| Librería | Versión | Hallazgos | Tipo | Corregida en |
|---|---|---|---|---|
| `org.apache.tomcat.embed:tomcat-embed-core` | 11.0.24 | 4 CRITICAL (CVE-2026-65182, CVE-2026-65637, CVE-2026-65905, CVE-2026-68525) | Salto de controles de acceso y de autenticación | 11.0.25 |
| `tools.jackson.core:jackson-core` y `jackson-databind` (Jackson 3, el de Spring Boot 4) | 3.1.5 | 5 HIGH | Denegación de servicio con JSON malicioso | 3.1.7 |
| `com.fasterxml.jackson.core:jackson-core` y `jackson-databind` (Jackson 2, llega con el SDK de Anthropic) | 2.21.5 | 5 HIGH | Denegación de servicio con JSON malicioso | 2.21.7 |

Lectura del resultado:

- **El sistema base no tiene hallazgos.** La imagen `eclipse-temurin:17.0.20.1_1-jre-noble` está limpia en HIGH y CRITICAL. Usar la etiqueta completa más reciente y una imagen final mínima (solo JRE, sin Maven ni JDK) reduce lo que se puede atacar.
- **Todo está en las dependencias Java,** y todas tienen corrección publicada. Es el mismo caso que describe el taller: usar la versión más reciente de Spring Boot no garantiza que sus dependencias estén libres de vulnerabilidades conocidas.
- **El riesgo más alto es Tomcat,** porque es el servidor que recibe todas las peticiones HTTP. Los hallazgos de Jackson permitirían tumbar la aplicación enviando un JSON preparado, y la API de Pet Finder recibe JSON.

## Qué hicimos con los hallazgos

Spring Boot define las versiones de sus dependencias con propiedades que el proyecto puede sobrescribir. Se fijaron en el `pom.xml` las versiones corregidas, subiendo solo el número de parche, que es el cambio con menos riesgo de romper algo (commit [`2d624c0`](https://github.com/DrearSanti/pet-finder-dyas/commit/2d624c0), PR [#32](https://github.com/DrearSanti/pet-finder-dyas/pull/32)):

```xml
<!-- Versiones corregidas de dependencias que trae Spring Boot 4.1.1 (escaneo Trivy de la imagen).
     Quitar cuando Spring Boot traiga estas versiones o unas mayores. -->
<tomcat.version>11.0.27</tomcat.version>
<jackson-bom.version>3.1.8</jackson-bom.version>
<jackson-2-bom.version>2.21.8</jackson-2-bom.version>
```

Después se volvió a correr `./mvnw clean verify` (BUILD SUCCESS), se reconstruyó la imagen, se comprobó con `docker compose up` que la aplicación sigue `healthy` y se escaneó de nuevo.

### Resultado después de la corrección: 0 hallazgos

```text
Report Summary

┌─────────────────────────────┬────────┬─────────────────┐
│           Target            │  Type  │ Vulnerabilities │
├─────────────────────────────┼────────┼─────────────────┤
│ proyecto:dev (ubuntu 24.04) │ ubuntu │        0        │
├─────────────────────────────┼────────┼─────────────────┤
│ app/app.jar                 │  jar   │        0        │
└─────────────────────────────┴────────┴─────────────────┘
```

Dentro del `.jar` de la imagen quedaron `tomcat-embed-core-11.0.27`, `jackson-core/databind-3.1.8` y `jackson-core/databind-2.21.8`.

## Lista de materiales (SBOM)

```text
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache -v "<carpeta>:/out" aquasec/trivy:0.76.0 image --format cyclonedx --output /out/sbom.cdx.json proyecto:dev
```

El SBOM en formato CycloneDX lista **239 componentes**: el sistema operativo (Ubuntu 24.04) y 238 librerías, cada una con su versión. Sirve para responder en minutos si una vulnerabilidad publicada mañana afecta a la imagen ya desplegada, sin tener que reconstruirla ni escanearla de nuevo. Se generó fuera del repositorio y no se subió (`sbom*.json` está en el `.gitignore` del taller).

## Qué falta para hacerlo sostenible

- Las versiones fijadas a mano quedan viejas. Dependabot (o una revisión periódica) debe proponer las nuevas y, cuando Spring Boot traiga versiones corregidas, hay que quitar las tres propiedades del `pom.xml`.
- El escaneo debería correr en el pipeline de CI y fallar si aparece un hallazgo CRITICAL, en vez de depender de que alguien lo corra a mano.
- Escanear no dice quién construyó la imagen. El siguiente paso es firmarla en el pipeline (por ejemplo con Sigstore cosign) y verificar la firma antes de desplegar, como muestra el taller de [DevSecOps](https://github.com/CesarAVegaF312/DYAS-DevSecOps).
