# Installation

[ [english ![](imgs/en.png)](2-installation) ] [ spanish ![](imgs/sp.png) ]

### Requirements

* [Node/npm](https://nodejs.org)

### Global

Lo ideal es instalarlo globalmente, de otra manera deberías ejecutar `node_modules\.bin\x`, lo cual claramente dejaría de ser un atajo.

Instalemos global con npm o yarn:  
* npm: `npm i -g --engine-strict executor`  
 (`i` === `install`)
* yarn: `yarn add global executor`

El ejecutable ("x") deberia quedar en el [path](https://en.wikipedia.org/wiki/PATH_(variable)).

Para comprobar que fue instalado correctamente, ejecutamos en la consola: `x hello`, sin importar donde estas parado, debería devolver un mensaje como el siguiente:

![](imgs/hello-world.jpg)

### Executable

Como ya te diste cuenta el comando es "`x`" más los shortcuts configurados en el archivo de [configuración](3-configuration-es#configuration).  

Ejemplo: `x shortcut`

### Notes

Este comando ("x") es un CLI que se ejecuta en el contexto donde es ejecutado, o sea, que lee los archivos del directorio actual donde se ejecute, por ende si no encuentra el archivo de configuración dará un error (exit code 1).

[ [prev](1-why-es) ][ [next](3-configuration-es) ]
