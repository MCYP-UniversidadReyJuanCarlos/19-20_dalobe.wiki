# Introducción y contexto.  
# Objetivos, planificación y metodología.  
# Estado del arte.  
# Desarrollo/Implementación/Arquitectura  
# Validación y evaluación.


### COPY en lugar de ADD

Although ADD and COPY are functionally similar, generally speaking, COPY is preferred. That’s because it’s more transparent than ADD. COPY only supports the basic copying of local files into the container:

`ADD requirements.txt /tmp/`

>>>>>>

`COPY requirements.txt /tmp/`

While ADD has some features (like local-only tar extraction and remote URL support) that are not immediately obvious. Consequently, the best use for ADD is local tar file auto-extraction into the image, as in ADD rootfs.tar.xz /.

Care needs to be taken in implementing this control if the application requires functionality that is part of the ADD instruction, for example, if you need to retrieve files from remote URLS. En estos casos es preferible utilizar wget:

`ADD http://example.com/big.tar.xz /usr/src/things/`

>>>>>>

`RUN mkdir -p /usr/src/things \`
    `&& curl -SL http://example.com/big.tar.xz`


# Conclusiones y trabajo futuro.
# Bibliografía.
# Anexos

