# eXecutor

[ [english ![](imgs/en.png)](Home) ] [ spanish ![](imgs/sp.png) ] 

## Extended version

Continuación del [TL;DR](https://github.com/crystian/executor/blob/master/README.md):

Esta tool cuenta con deliciosos features el cual nos debería ahorra mucho tipeo (y errores de) que al final del día cuenta, pero la gracia es que se pueda compartir con todo el equipo y en un único lugar: "el repo".

**Notes:** Los ejemplos son con [docker](https://www.docker.com), pero esta tool no es especifica para esto, es mucho mas amplia, es para todo lo que se puede hacer en consola.

## Concepts

Conceptos que se mencionaran en la documentación:

* **Tool:** Este software/herramienta, puntualmente el comando "`x`".
* **CWD:** Current Working Directory (directorio actual).
* **Comando:** Programa ejecutable con posibilidad de enviarle múltiples argumentos.  
* **Consola:** "Ventana" desde donde se puede ejecutar comandos.
* **CLI:** [Command line Interface](https://en.wikipedia.org/wiki/Command-line_interface) Ejecutable para trabajar desde la consola, tipeando comandos.
* **Template:** Generalmente un texto con partes estáticas y otras dinámicas que se reemplazaran en tiempo de ejecución.
* **Interpolar:** Reemplazar por valores de variables

## Table of content

- [Why?](1-why#why)
- [Installation](2-installation#installation)
- [Configuration](3-configuration#configuration)
  * [sources](3-configuration#sources)
  * [configuration](3-configuration#configuration-1)
    + [options](3-configuration#options)
    + [data](3-configuration#data)
      - [predefined (def)](3-configuration#predefined-def)
      - [environments (env)](3-configuration#environments-env)
      - [package.json (pkg)](3-configuration#packagejson-pkg)
      - [templates](3-configuration#templates)
      - [shortcuts](3-configuration#shortcuts)
- [Bonus track](4-bonus)
- [contributing](5-contributing)


[ prev ][ [next](1-why-es) ]
