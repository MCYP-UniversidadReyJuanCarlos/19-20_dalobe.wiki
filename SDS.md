# Introducción y contexto.


El objetivo del presente documento es describir el proceso de diseño y desarrollo de una herramienta capaz de analizar y aplicar buenas prácticas de seguridad sobre contenedores e imágenes Docker.

El proyecto se plantea como trabajo de fin de master del 'Master en Ciberseguridad y Privacidad' por la Universidad Rey Juan Carlos.
 
En este documento se presentará en detalle el estudio, análisis, arquitectura e implementación de una aplicación realizada desde cero, el objetivo de la aplicación es el de analizar y aplicar buenas prácticas de seguridad sobre contenedores e imágenes Docker.

Para la realización del trabajo se ha tomado como referencia el análisis de CIS Docker Benchmark: [https://www.cisecurity.org/benchmark/docker/](https://www.cisecurity.org/benchmark/docker/), a partir de dicho documento se ha implementado la detección y corrección de un subconjunto de buenas prácticas definidas en dicho documento.

Para realizar esta detección y corrección, la herramienta se podrá ejecutar utilizando un enfoque estático o dinámico. A continuación detallamos en qué consiste cada uno de ellos:

* Enfoque Dinámico: La herramienta analiza un contenedor en ejecución y tratará evaluar qué medidas se pueden aplicar a dicho contenedor para robustecer la seguridad del contenedor. La salida de este proceso será un reporte con las vulnerabilidades encontradas y un fichero Dockerfile con las correcciones sugeridas.

Contenedor en ejecución -------> SDS - Análisis dinámico -----------> Reporte + Dockerfile


Caso de uso: Un ingeniero devops en una organización se descarga una imagen desde docker hub y ejecutándolo en local o un entorno sandbox, se le sugiere un nuevo Dockerfile de inicio aplicando buenas prácticas de seguridad en Docker. Para ejecutar un enfoque dinámico la herramienta debe descargarse del repositorio y ejecutarse en la misma máquina host donde esté ejecutándose el contenedor Docker a evaluar. Para la ejecución en este modo la aplicación aceptará como dato de entrada el identificador del contenedor a través del API Rest definido en la aplicación.

* Enfoque Estático: A partir de un fichero Dockerfile, la herramienta parseará e identificará posibles vulnerabilidades. La salida de este proceso será un reporte con las vulnerabilidades encontradas y un fichero Dockerfile con las correcciones sugeridas.
Para realizar un análisis utilizando el enfoque estático, se puede ejecutar mediante un cliente API REST o utilizando la interfaz de usuario desarrollada. La aplicación junto con la interfaz de usuario puede utilizarse en la siguiente URL: [http://sds-application.herokuapp.com/](http://sds-application.herokuapp.com/)

Dockerfile -------> SDS - Análisis dinámico -----------> Reporte + Dockerfile

Caso de uso: Dentro de los distintos pipelines de la organización, al detectar un repositorio de una aplicación con Dockerfile, se analiza y se sugiere un Dockerfile con las mejoras en materia de seguridad.


# Objetivos
Los objetivos del trabajo son los siguientes:

* Análisis de las herramientas más relevantes de detección de vulnerabilidades sobre Docker
* Estudio del CIS Benchmark
* Desarrollo de una aplicación de análisis de seguridad desde cero
* Implementación mediante un lenguaje de programación sin experiencia previa: Python
* Aplicar los conceptos aprendidos en las distintas asignaturas estudiadas durante el transcurso del Master, principalmente aquellas orientadas a realizar un desarrollo de software seguro.

El análisis y selección de las buenas prácticas implementadas en la herramienta se ha realizado basándonos en los siguientes criterios:

- La vulnerabilidad/buena práctica/control permite una autocorrección automática en el Dockerfile. En el documento de CIS Docker Benchmark, se detallan controles cuya corrección no es posible a través del fichero Dockerfile. Por ejemplo, si existe una parametrización o instalación incorrecta del demonio de Docker.
- La complejidad técnica de la buena práctica permite la implementación de su corrección. Muchas de las medidas y buenas prácticas del CIS Benchmark tienen un transfondo técnico muy importante que dificulta el desarrollo de su corrección. 
- Se han priorizado buenas prácticas que generalmente no son implementadas (por ejemplo: HEALTHCHECK)
- Se han priorizado buenas prácticas que generalmente son implementadas incorrectamente (por ejemplo: COPY/ADD)

# Funcionalidades
A continuación listaremos y describiremos los distintos controles analizados y cuya autocorrección se ha implementado en la aplicación.
Para cada control describiremos en qué consiste, cómo se ha implementado la detección y cómo se genera la autocorrección en el Dockerfile.

### Contenedor en ejecución con usuario root
#### Descripción
Se considera una buena práctica ejecutar el contenedor como usuario no root cuando sea posible. Esto puede ser realizado mediante la directiva USER en el Dockerfile o través de la ejecuión de instrucciones dentro de las directivas 'CMD' or 'ENTRYPOINT'.

#### Detección
Para la detección en modo dinámico se utiliza el API para Python que proporciona Docker: [https://docker-py.readthedocs.io/en/stable/](https://docker-py.readthedocs.io/en/stable/).
A través de dicho API, podemos inspeccionar un contenedor en ejecución y obtener el usuario del contenedor.

`inspection = APIClient().inspect_container(container.name)`
`user = (inspection.get("Config").get("User"))`

Para la detección de este control en modo estático, a partir de un Dockerfile, se utiliza un parseo para verificar el uso de la instrucción USER está incluida en dicho Dockerfile.

    def evaluate_dockerfile(instructions):
        user_instruction = list(filter(lambda x: x['instruction'] == 'USER', instructions))
        if not user_instruction:
            return {'evaluation': 'KO',
                    'code': 'DOCKERFILE_RUNNING_USER',
                    'description': 'It is a good practice to create a user for each container image different from '
                                   'default (root).'
                    }
        return {'evaluation': 'OK'}

#### Autocorrección
La autocorrección para esta vulnerabilidad se basa en que el Dockerfile para cada imagen debe contener la siguiente información: USER <username o ID>
Para hacer uso de esa instrucción es necesario utilizar la instrucción 'useradd' para añadir un usuario específico. Teniendo en cuenta esto la corrección que se aplica en el Dockerfile será:

`RUN useradd -d /home/username -m -s /bin/bash username`
`USER username`


### Healthcheck
#### Descripción
Se considera una buena práctica de seguridad la inclusión de la instrucción HEALTCHECK en las imagenes con el fin de asegurar que se chequean el estado de los contenedores en ejecución.
El objetivo de incluir la instrucción HEALTHCHECK es la de controlar la disponibilidad de nuestro servicio. Añadiendo esta instrucción en el Dockerfile nos aseguramos que una vez que el contenedor se encuentra en ejecución el demonio de docker chequeará periódicamente el estado de nuestra instancia en ejecución, el demonio de Docker podría matar procesos de contenedores que no estén respondiendo correctamente a este mecanismo de healthcheck.

#### Detección
Para la detección en modo dinámico se utiliza el API para Python que proporciona Docker: [https://docker-py.readthedocs.io/en/stable/](https://docker-py.readthedocs.io/en/stable/).
A través de dicho API, podemos inspeccionar un contenedor en ejecución y obtener el usuario del contenedor.

`inspection = APIClient().inspect_container(container.name)`
`healthcheck = (inspection.get("Config").get("Healthcheck"))`

Para la detección de este control en modo estático, a partir de un Dockerfile, se utiliza un parseo para verificar el uso de la instrucción HEALTHCHECK incluida en dicho Dockerfile.

#### Autocorrección
Para la autocorrección se propone un Dockerfile con las siguientes instrucciones:
`COPY docker-healthcheck /usr/local/bin/`
`HEALTHCHECK CMD ["docker-healthcheck"]`
Como ejemplo de script de docker-healthcheck se propone el siguiente fichero: [https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/blob/master/templates/docker-healthcheck](https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/blob/master/templates/docker-healthcheck)

### Uso de COPY en lugar de ADD
#### Descripción
Aunque ADD y COPY son funcionalmente similares, generalmente COPY debe ser utilizado. Las razones son porque es más transparente que ADD y solo soporta el copiado de ficheros locales en el contenedor:

`ADD requirements.txt /tmp/`

>>>>>>

`COPY requirements.txt /tmp/`

El comando ADD tiene algunas otras características (como la extracción de ficheros locales .tar o la inclusión de ficheros remotos mediante URL. Estos usos son muy específicos y puntuales.
#### Detección
La detección de este control es complejo ya que el comando ADD tienes funciones que son lícitas y que no son obvias, consecuentemente se han implementado distintos mecanismos para chequear los usos apropiados de ADD y no proponer cambios o correcciones que no aplican. Se han considerado usos apropiados la autoextracción de fichero tar y la obtención de un fichero de una URL remota.

#### Autocorrección
Como corrección se propone el uso de la directiva COPY donde el uso de ADD no sea válido.

### Verificación que las instrucciones de actualización no están aisladas en el Dockerfile
#### Descripción
No se deben utilizar instrucciones de actualizaciones del gestor de paquetes del SO tales como 'apt-get uptdate' o 'yum update' aisladas en una sola línea.
La razón es que añadiendo instrucciones de actualización en una única línea en el Dockerfile  causará que la capa que genera la actualización en la creación de la imagen sea cacheada. Esto implica, que la siguiente vez que se construya una imagen utilizando la misma instrucción se utilizará la capa previamente cacheada, evitando que posibles actualizaciones sean aplicadas.
#### Detección
Esta validación se realiza solamente durante el análisis estático del fichero Dockerfile,
Se detecta el uso de instrucciones apt-get aisladas dentro del Dockerfile.
Use only one apt-get instruction. Always combine RUN apt-get update with apt-get '
                                   'install in the same RUN statement.

#### Autocorrección
Para la corrección se combinan las instrucciones apt-get existentes en el Dockerfile y se incluyen junto con 'apt-get install' en la misma instrucción.

# Planificación y metodología.
El desarrollo de la aplicación se ha realizado de una manera incremental e iterativa.
Para gestión de tareas se ha utilizado el tablero proporcionado por github: [https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/projects/1](https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/projects/1)


# Estado del arte
Existen algunas herramientas de detección de vulnerabilidades que han sido evaluadas durante la ejecución del trabajo, pero no se han encontrado herramientas relevantes que implementen o sugieran las correcciones necesarias en el Dockerfile, que es el objetivo principal del trabajo, a continuación se listan las principales herramientas existentes actualmente relativas a la detección de vulnerabilidades de seguridad en Docker:

* Clair: Proyecto opensource escrito en go.

* Anchore: Proyecto opensource escrito en python: [https://github.com/anchore/anchore](https://github.com/anchore/anchore)

* Dagda: Solución opensource desarrollada integramente en Python que permite el análisis en imágenes docker para la detección de vulnerabilidades conocidas, como troyanos, virus, malware y otros riesgos en imagenes y contenedores docker en ejecución. La herramienta realiza una carga inicial de vulnerabilidades de distintas fuentes.

* Aqua Microscanner: Muy sencilla de incluir en el pipeline mediante su plugin de Jenkins.

* Twist cli - twistlock: Fue comprada por PaloAlto Networks, no dispone de versión descargable de evaluación. Compentidor directo de Aqua.

# Desarrollo/Implementación/Arquitectura
## Arquitectura de la aplicación
A continuación se muestra un diagrama de la arquitectura de la aplicación:
![Diagrama de arquitectura](https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/blob/master/resources/SDS_architecture.png)

## Arquitectura de desarrollo

El desarrollo de la aplicación se ha realizado mediante el lenguaje de programación Python. El código de la aplicación esta versionado y puede descargarse desde el repositorio de la Universidad Rey Juan Carlos: [https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/blob/master/api/sdsapi_v1.0.0.yaml](https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/blob/master/api/sdsapi_v1.0.0.yaml)

Para la implementación y desarrollo de la aplicación se han utilizado buenas prácticas en el desarrollo de aplicaciones, entre ellas:
- Desarrollo guiado por Tests (TDD)
- Uso de git, desarrollo en ramas en integración posterior en rama master.
- Separación de capas en la aplicación (API, servicio e infraestructura).
- Desarrollo de un pipeline de integración continua.
- Desarrollo de un pipeline de despliegue continuo en plataforma cloud.
- Aplicación de buenas prácticas de seguridad de aplicaciones (validaciones de datos de entrada, validación de dependencias, …)

La aplicación proporciona una API rest definida mediante la especificación OpenAPI, puede consultarse aquí:
[https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/blob/master/api/sdsapi_v1.0.0.yaml](https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/blob/master/api/sdsapi_v1.0.0.yaml)

Esta API proporciona el acceso tanto para el análisis dinámico como el análisis estático de vulnerabilidades.

El Backend de la aplicación está desarrollo con Python, utilizando el framework Flask para la implementación de los endpoints de API-REST y los utilizados por el frontal/UI de la aplicación.

La aplicación cuenta con un motor de parseo de ficheros Dockerfile para la realización del escaneo estático. La función de este motor es obtener una estructura o diccionario que facilite la gestión y análisis posterior por la herramienta. Es decir, a partir del fichero de texto de entrada, el motor generará un diccionario con metainformación de las distintas directivas que existen el fichero Dockerfile. Este motor se desarrolló en la fase inicial o Sprint0, ya que constituye la herramienta principal para realizar una gestión y análisis de la información que contine un Dockerfile. Incluir imagen.


La aplicación, además de proporcionar una interfaz a través de API-REST, también cuenta con un frontal con interfaz de usuario. Aunque inicialmente no estaba planificado dentro de las tareas y objetivos del trabajo, se ha implementado un frontal con interfaz de usuario, para el desarrollo de este frontal un motor de templates para Python, jinja2, este motor de templates posibilita la generación de código en lado servidor utilizando templates html. La aplicación de usuario, es responsive y se adapta a distintos dispositivos/resoluciones.

La aplicación se ha diseñado y probado para no ser vulnerable a los ataques más utilizados y listados en OWASP top 10. A continuación enumeramos las medidas implementadas para evitar dichas vulnerabilidades.

#### Controles de seguridad en la aplicación
* Validaciones de datos de entrada
Los datos de entrada de la aplicación en para el análisis dinámico es el identificador del contenedor en ejecución.
Para el análisis estático el parámetro de entrada será un fichero Dockerfile.
Para ambos datos de entrada se realizará una validación basada en whitelisting para permitir solo carácteres válidos y evitar comportamientos fallidos e inseguros de la aplicación.

* XSS
Al contar la aplicación con un frontal web en el que el usuario puede introducir su Dockerfile, debemos sanitizar y validar correctamente este dato de entrada así como el encoding de la salida que se mostrará en la interfaz de usuario para evitar posibles ataques de CrossSiteScripting.
Teniendo en cuenta que el framework utilizado para generar el frontal web es Jinja2, utilizamos la funcionalidad que nos proporciona este framework para introducir el auto escapado automático de la respuesta. Para ello, configuramos las siguientes opciones en la generación de nuestro template en nuestro servidor:

_env = Environment(_
    _loader=FileSystemLoader(searchpath="project/resource/templates/"),_
    _autoescape=select_autoescape(['html'])_
_)_

Los templates de jinja2 pueden ser vulnerables a ataques de XSS si el entorno de ejecución tiene la opción de 'autoscape' a 'False'. Con las opciones anteriores explicitamente establecemos dicha opción a True para prevenir este tipo de ataques.

* Server Side Template Injection
El framework utilizado para generar el frontal web es Jinja2, es un motor de templates html que renderiza la página en el lado servidor de la aplicación. Este tipo de implementación puede ser vulnerable a ataques de tipo 'Server Side Template Injection', referencia.
Para mitigar esta vulnerabilidad se realizan validaciones basadas en whitelisting en las entradas de usuario. En nuestro caso, el fichero Dockerfile a analizar.

* Validación de dependencias
En el desarrollo de aplicaciones la mayor parte del código que forma la aplicación lo forman las dependencias externas, en forma de librerías o herramientas externas. Por lo tanto, es imprescindible realizar una validación de herramientas y librerías a través de sus versiones para detectar posibles vulnerabilidades.

* Generación de una imagen Docker robusta
El pipeline desarrollado para la generación de la imagen y su posterior despliegue en cloud se realiza generando una imagen Docker. El dockerfile se ha generado cumpliendo los controles y buenas prácticas que efectua la aplicación.

Por ejemplo, para una correcta implementación del mecanismo de healthcheck en la aplicación, hemos creado un endpoint para chequear el estado del aplicación, este mecanismo devolverá OK si la aplicación está correctamente desplegada y en ejecución. Para utilizarlo añadimos en nuestro Dockerfile la siguiente instrucción:

`HEALTHCHECK --interval=5m --timeout=3s CMD curl -f http://localhost/sds/health || exit 1`

#### Estrategia de testing
El desarrollo de la aplicación se ha realizado siguiendo una aproximación mediante TDD, es decir construyendo y guiando el desarrollo con la creación inicial de tests. La aplicación cuenta con los siguientes tipos de tests implementados:

* Tests unitarios
* Tests de componente
* Tests de integración

## Arquitectura de despliegue y ejecución
El despliegue e integración continua se realiza en una plataforma cloud (Heroku). Se han configurado dos acciones o pipelines en github para facilitar una aproximación de integración y despliegue continuo.
* Pipeline de integración continua. Tests con distintas versiones, referencia al pipeline en el anexo. El código de este pipeline puede consultarse aquí:

[https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/blob/master/.github/workflows/python-app.yml](https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/blob/master/.github/workflows/python-app.yml)

* Pipeline de despliegue continuo. Creación de contenedor Docker y despliegue del contenedor en plataforma Cloud, referencia al pipeline en el anexo.
La herramienta queda desplegada y accesible en la siguiente url: 

[http://sds-application.herokuapp.com/](http://sds-application.herokuapp.com/)

El código de este pipeline puede consultarse aquí:

[https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/blob/master/.github/workflows/publish-app.yml](https://github.com/MCYP-UniversidadReyJuanCarlos/19-20_dalobe/blob/master/.github/workflows/publish-app.yml)


# Conclusiones y trabajo futuro
A continuación listamos distintas puntos de mejora, funcionalidades que pueden realizarse de cara a evolucionar la aplicación desarrollada.

### Implementación de más controles definidos en CIS Docker Benchmark

### Integración con github mediante OAuth2

### Mejora de la interfaz de usuario

### Integración en pipeline a través de la generación de un plugin para Jenkins.


# Bibliografía.

* https://www.cisecurity.org/benchmark/docker/
* https://anchore.com/blog/difference-anchore-clair-coreos/
* https://landing.google.com/sre/resources/foundationsandprinciples/srs-book/
* https://owasp.org/www-community/attacks/xss/
* https://owasp.org/www-community/attacks/Server-Side_Includes_(SSI)_Injection
* https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
* https://docs.docker.com/engine/reference/builder/#healthcheck


# Anexos
## Cobertura de test unitarios, componentes e integración
Mediante herramienta coverage en pipeline
## Escaneo de calidad de código
Mediante herramienta Lint
## Vulnerabilidades
Análisis de dependencias con snyk



