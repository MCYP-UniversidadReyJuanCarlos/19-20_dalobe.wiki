# Introducción y contexto.
Diseño y desarrollo de una herramienta capaz de analizar y aplicar buenas prácticas de seguridad sobre contenedores e imágenes Docker.
Nos basaremos en el análisis de CIS benchmark para diseñar e implementar una herramienta que aplique un subconjunto de las buenas prácticas definidas en el documento. El objetivo de la herramienta será detectar e implementar autocorrecciones automáticas.
La detección se podrá realizar utilizando un enfoque estático o dinámico.

Enfoque Dinámico: la herramienta analiza un contenedor en ejecución y tratará evaluar qué medidas se pueden aplicar a dicho contenedor para robustecer la seguridad del contenedor. La salida de este proceso será un reporte con las vulnerabilidades encontradas y un fichero Dockerfile con las correcciones.
Caso de uso: Un devops se descarga una imagen desde docker hub y ejecutándo en local o un entorno sandbox, se le sugiere un ‘hardening’ de inicio aplicando buenas prácticas de seguridad en Docker.

Enfoque Estático: A partir de un fichero Dockerfile, la herramienta parseará e identificará posibles vulnerabilidades. La salida de este proceso será un reporte con las vulnerabilidades encontradas y un fichero Dockerfile con las correcciones.
Caso de uso: Dentro de los distintos pipelines de la organización, al detectar un repositorio de una aplicación con Dockerfile, se analiza y se sugiere un Dockerfile con las mejoras en materia de seguridad.

# Objetivos
Análisis de las herramientas más relevantes de detección de vulnerabilidades sobre Docker
Estudio del CIS Benchmark
Desarrollo de una aplicación de análisis de seguridad desde cero
Implementación mediante un lenguaje de programación sin experiencia previa: Python

# Planificación y metodología.  
# Estado del arte.  
# Desarrollo/Implementación/Arquitectura
El desarrollo de la aplicación será mediante el lenguaje de programación Python.
Para la implementación y desarrollo de la aplicación se utilizarán buenas prácticas de desarrollo:
Desarrollo guiado por TDD
Gitflow
Separación de capas (API, servicio e infraestructura)
Pipeline y control de cambios en rama master
Aplicación de buenas prácticas de seguridad de aplicaciones (validaciones de datos de entrada, validación de dependencias, …)
 
# Validaciones y correciones.
### Container running with root user

### Healthcheck




HEALTHCHECK
Explicit health checks are not added to official images for a number of reasons, some of which include:

many users will have their own idea of what "healthy" means and credentials change over time making generic health checks hard to define
after upgrading their images, current users will have extra unexpected load on their systems for healthchecks they don't necessarily need/want and may be unaware of
Kubernetes does not use Docker's heath checks (opting instead for separate liveness and readiness probes)
sometimes things like databases will take too long to initialize, and a defined health check will often cause the orchestration system to prematurely kill the container (docker-library/mysql#439 for instance)
The docker-library/healthcheck repository is to serve as an example for creating your own image derived from the prototypes present. They serve to showcase the best practices in creating your own healthcheck for your specific task and needs.


### COPY en lugar de ADD
Aunque ADD y COPY son funcionalmente similares, generalmente COPY debe ser utilizado. Las razones son porque es más transparente que ADD y solo soporta el copiado de ficheros locales en el contenedor:

`ADD requirements.txt /tmp/`

>>>>>>

`COPY requirements.txt /tmp/`

El comando ADD tiene algunas otras características (como la extracción de ficheros locales .tar o la inclusión de ficheros remotos mediante URL. Estos usos son muy específicos y puntuales.

Correcciones implementadas:
While ADD has some features (like local-only tar extraction and remote URL support) that are not immediately obvious. Consequently, the best use for ADD is local tar file auto-extraction into the image, as in ADD rootfs.tar.xz /.
Care needs to be taken in implementing this control if the application requires functionality that is part of the ADD instruction, for example, if you need to retrieve files from remote URLS. En estos casos es preferible utilizar wget:

`ADD http://example.com/big.tar.xz /usr/src/things/`

>>>>>>

`RUN mkdir -p /usr/src/things \`
    `&& curl -SL http://example.com/big.tar.xz`


# Conclusiones y trabajo futuro.
## Implementación de validaciones adicionales
[..]
## Integración con github mediante OAuth2
[..]
## Despliegue en plataforma cloud
Despliegue en plataforma cloud con publicación de endpoint para validar Dockerfile a través de su contenido.
[..]

# Bibliografía.
# Anexos
##Covertura de test unitarios, componentes e integración
Mediante herramienta coverage en pipeline
##Escaneo de calidad de código
Mediante herramienta Lint
##Sonar
Integración son Sonar
##Vulnerabilidades
Análisis de dependencias ocon snyk



