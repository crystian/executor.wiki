# eXecutor

## Table of content

- [eXecutor](#executor)
  * [Table of content](#table-of-content)
  * [Extended version](#extended-version)
  * [Concepts](#concepts)
  * [Typical scenario](#typical-scenario)
    + [Problem](#problem)
    + [Solution](#solution)
- [Installation](#installation)
    + [Requirements](#requirements)
    + [Global](#global)
    + [Executable](#executable)
    + [Notes](#notes)
- [Configuration](#configuration)
  * [sources](#sources)
    + [package.json](#packagejson)
    + [executor.json](#executorjson)
    + [custom.json](#customjson)
  * [config](#config)
    + [options](#options)
    + [data](#data)
      - [templates](#templates)
        * [use](#use)
        * [features](#features)
    + [shortcuts](#shortcuts)
    + [predefined (def)](#predefined--def-)
    + [environments (env)](#environments--env-)
    + [package.json (pkg)](#packagejson--pkg-)
    + [Summary](#summary)
  * [Bonus track](#bonus-track)
    + [Config file sample](#config-file-sample)
- [contributing](#contributing)


## Extended version

Esta tool cuenta con deliciosos features el cual nos debería ahorra mucho tipeo (y errores de) que al final del dia cuenta, pero la gracia es que se pueda compartir con todo el equipo y en un único lugar: "el repo".

**Notes:** Los ejemplos son con docker, pero esta tool no es especifica para esto, es mucho mas amplia, es para todo lo que se puede hacer en consola.

## Concepts

* **Tool:** Este software/herramienta, puntualmente el comando "`x`".
* **CWD:** Current Working Directory (directorio actual).
* **Comando:** Programa ejecutable con posibilidad de enviarle múltiples argumentos.  
* **Consola:** "Ventana" desde donde se puede ejecutar comandos.
* **CLI:** [Command line Interface](https://en.wikipedia.org/wiki/Command-line_interface) Ejecutable para trabajar desde la consola, tipeando comandos.
* **Template** Generalmente un texto con partes estáticas y otras dinámicas que se reemplazaran en tiempo de ejecucion.
* **Interpolar** Reemplazar por valores de variables  

## Typical scenario

### Problem

Vamos a los bifes con un **ejemplo** rapido asi se entiende mejor el concepto:

Simulemos que ejectuamos estos comandos constantemente:
```
docker run --rm -it --name myProject-dev myProject-dev sh
...
docker run --rm -it --name myProject-prod myProject-prod sh
```
Constantemente tenes que escribir lo anterior, y se pone más divertido con los mapeos:
```
docker run --rm -it -p 4200:4200 -p 49153:49153 -v /choclo:... --name myProject-dev myProject-dev sh
... 
docker run --rm -it -p 4200:4200 -p 49153:49153 -v /choclo:... --name myProject-prod myProject-prod sh  
```

Para esto llegó `scripts` de npm en el `package.json`! Nos debería quedar algo asi:
```
"runDev": "docker run --rm -it -p 4200:4200 -v /choclo:... --name myProject-dev myProject sh",
"runProd": "docker run --rm -it -p 4200:4200 -v /choclo:... --name myProject-dev myProject sh",
```
Para luego ejectuar: `npm run runDev` o `npm run runProd`.
 
Pero como vemos, hay "código" repetido, y si multiplicamos por variables, podrían ser muchas líneas con pequeñas diferencias y si cambiamos algo en alguna de ellas potencialmente tenes que replicarlo en el resto, y como buenos programadores que somos evitamos el duplicado (no?).

### Solution
Necesitamos algo más flexible y dinamico que permita escalar mejor. El _approach_ elegido para solucionar esto en esta tool es el de "templetear", con una configuración similar a esta:

```
"project"="myProject"
"devName"="${project}-dev"
"prodName"="${project}-prod"
"dockerRun"="docker run --rm -it -p 4200:4200 -p 49153:49153 -v /choclo:... --name"
"runDev" =${dockerRun} ${devName} ${devName} sh
"runProd"=${dockerRun} ${prodName} ${prodName} sh
```
Y luego se ejectuaria con: `x runDev` o `x runProd`.

Ahora, imaginemos que todo el equipo de trabajo tiene la misma configuración, comandos rapidos y normalizados, hablariamos el mismo idioma y podríamos sentirnos como en "casa" frente a otra máquina!

  
# Installation

### Requirements

* [Node/npm](https://nodejs.org)

### Global

Lo ideal es instalarlo globalmente, de otra manera deberías ejecutar `node_modules\.bin\x`, lo cual claramente dejaría de ser un atajo.

Instalemos global con npm o yarn:  

* npm: `npm i -g --engine-strict executor` (`i` === `install`)
* yarn: `yarn add global executor` (de preferencia)

El ejecutable (`x`) deberia quedar en el [path](https://en.wikipedia.org/wiki/PATH_(variable)).

Para comprobar que fue instalado correctamente, ejecutamos en la consola: `x hello`, sin importar donde estas parado, debería devolver un mensaje como el siguiente:

![](imgs/hello-world.jpg)

### Executable

Como ya te habrás dado cuenta el comando es `x` más los shortcuts configurados en el archivo de configuración.  
Ejemplo: `x shortcut`

### Notes
Este comando (`x`) es un CLI que se ejecuta en el contexto donde es ejecutado, o sea, que lee los archivos del directorio actual donde se ejecute, por ende si no encuentra el archivo de configuración dará un error.

# Configuration

## sources

Toda la magia se configura desde 3 posibles archivos. Como se menciono antes **no es necesario un proyecto "node"**, esta tool sirve para **cualquier** tipo de proyecto en el que quieras tener atajos de comandos.

La configuracion se realiza mendiante el formato [json](https://www.json.org).

Los archivos pueden ser: `package.json`, `executor.json` y `elNombreQueQuieras.json`, la configuracion puede estar en cualquiera de los tres y es identica en cada caso.

### package.json

Clasico archivo de practicamente cualquier aplicacion node e incluso web.
Para utilizar este archivo como fuente, simplemente agregar el atributo: `executor` y dentro la [configuracion](#config) de los shortcuts, ejemplo:
```
{
  "name": "myProject",
  "version": "0.0.1",
  "scripts": {
    ...
  },
  "dependencies": {
    ...
  },
  "devDependencies": {
    ...
  },
  "executor": {
  >> here! <<
  }
}
```

### executor.json

Archivo "standalone" con la [configuracion](#config). 

**Notes:** 
* Puede convivir con `package.json`, ganando desacople, sin necesidad de agregar el atributo `executor` en el `package.json`
* Debe tener especificamente ese nombre.

### custom.json

Archivo "standalone" [configurado](#config) desde `package.json` para el caso de que se quiera renombrar el archivo `executor.json` o ubicar en otra carpeta, ejemplo:
```
  "executor": {
    "configFile": "myConf.json"
  }
```

**Notes:**
* Si se configura este archivo, se omitira la lectura de `executor.json` aunque este exista en la misma carpeta.

## config

Comencemos a ver como se configura esta tool y que opciones tiene, tenemos dos conceptos: `options` y `data` veamos cada uno.

### options

* `dry`: _boolean_ = `false`  
Permite ejecutar esta tool pero no ejecuta el comando, útil para debuguear y armar nuevos comandos.
* `showTime`: _boolean_ = `true`  
Muestra el tiempo total de ejecución al final del mismo.
* `showCommand`: _boolean_ = `true`  
Muestra el comando a ejecutar.    
**Nota:** Si `dry` esta activo, se mostrará el comando sin importar el estado de `showCommand`.
* `useColors`: _boolean_ = `true`  
La salida de la consola se mostrará con colores, si interfiere con los colores de tu consola, podes cancelarlo con `false`
* `colors`: {`primary`, `secondary`, `alert`}  
Se pueden customizar estos colores, utilizar esta [tabla](https://stackoverflow.com/questions/9781218/how-to-change-node-jss-console-font-color).

### data

La "data" es el contenido que luego se formateara/convertira en un string simple para la consola.

Se interpola la "data" con el delimitador: '`${ }`', esto permite armar `string`s en formato de template, donde habrá placeholders (marcas) que serán reemplazados por el valor de la variable dentro del delimitador.  

Como fuente de "data" tenemos a estas 5: `templates`, `shortcuts`, `env`, `def`, `pkg`.   

**Notes:**  
* No se interpola utilizando el feature de ECMAScript, se realiza un replace.  
* El orden es importante, los templates deben definirse antes de utilizarse. 

Veamo cada fuente de "data": 

#### templates

Son los `string`s que pueden servir para armar varios shortcuts, con la consiguiente reutilización y fácil mantenimiento.

##### use  

Ejemplo:
```
templates: {
  "variable1": "foo",
  "variable2": "${variable1} bar" 
}
```
El resultado sera: `foo bar`


##### features
 
* Se pueden hacer templates con templates anidados.  
Ejemplo: `templates: {templateUnion: "${template1} and ${template2}"}`
* Se pueden crear sub-objetos para tenerlo mejor organizado  
Ejemplo: `imageName` 
```
"templates": {
  "project": "myProject",
  "imageName": {
    "base": "${project}-base",
    "dev": "${project}-dev",
    "prod": "${project}-prod"
  }
}
```
* Se puede acceder a sub-objetos utilizando el operador: '`.`'  
Ejemplo: `Imagen: ${imageName.prod}`, resultado: `myProyect-prod`
* Soporta infinito número de sub-objetos


### shortcuts

Llegamos a los famosos "shortcuts", se interpola de la misma manera que los templates, con lo cual hereda sus features, y agrega:

* Podemos utilizar otros shortcuts como templates.
* Cada sub-objeto no solo sirve como separador como en el caso de templates, sino que también es un separador de argumentos.  
Ejemplo _(disculpas por lo burdo, es para que se entienda)_: 
```
templates: {
  "project": "myProject",
  "imageName": {
    "prod": "${project}-prod"
  }
}
shortcuts: {
  changeDir: "cd ${imageName.prod}", // unico argumento
  removeDir: "rm ${imageName.prod}", // unico argumento
  
  dir: {                             // primer argumento
    change: "cd ${imageName.prod}",  // segundo argumento
    remove: "rm ${imageName.prod}"   // segundo argumento 
  },
  
  showCommandChangeDir: "echo ${dir.change}" // unico argumento, y utilizaria el "." como un template 
}
```
Los shortcuts listos para ejecutar serian:
```
> x changeDir
> x removeDir
> x dir change
> x dir remove
> x showCommandChangeDir
```

En este ejemplo podemos ver tres casos:  
1) Ejecución con 1 solo argumento  
2) Ejecución con 2 argumentos  
3) Ejecución con 1 solo argumento, pero internamente lo armo con el operador de '`.`' como si fuese un template.
  
Como podemos ver queda a nuestro exclusivo criterio como queremos formarlo, la flexibilidad está dada.

**Tip:** En mi caso particular, prefiero: "subject + verb" en 2 argumentos. Si bien no es gramaticalmente correcto, me es más útil para alternar comandos ya que muchas veces lo que más me cambia son los verbos entre comandos (generalizando obviamente). Como el caso de `e dir change`

### predefined (def)

También tenemos algunos valores predefinidos (read-only) para poder usar en los templates, por el momento solo el `cwd`, luego la lista irá creciendo "on demand".  
Ejemplo: `echo este es el folder actual: ${def.cwd}`

* `cwd`: directorio actual sin importar el sistema operativo.

### environments (env)

Variables del ambiente.  
Simplemente utilizar el objeto `env` y luego el nombre de la variable.

Ejemplo: `echo this is the path: ${env.path}`  

### package.json (pkg)

Archivo `package.json` local.  
Se lee el archivo `package.json` (si es que existe en la carpeta de ejecucion) y se puede acceder a su configuracion, ejemplo:

Ejemplo: `echo actual version: ${pkg.path}`

O los `scripts` pueden ser fuente para los shortcuts:
```
{
  "name": "myProject",
  "version": "0.0.1",
  "scripts": {
    "build": "ng build"
  },
  "executor": {
    "shortcuts": {
      "build-prod": "${pkg.scripts.build} --prod"
    }
  }
}
```

### Summary

Con lo cual, para conformar los shortcuts y sin repetir "código" tenemos 5 fuentes en este orden:

1) `env`
2) `def`
3) `pkg`
4) `templates`
5) `shortcuts`

**Notes:**   
* Los parámetros siguientes al último argumento se enviaran al shortcut tal cual fueron enviados.
Ejemplo: `e mochaShortcut --watch` 
* En el caso de no encontrar alguna key en las diferentes fuentes, terminara la ejecucion con un error.
* Tener en cuenta el orden, en el cual tambien se pueden ir sobre-escribiendo las fuentes.

## Bonus track

* Si no se encontro un shortcut y esta configurado esa carpeta, mostrara los "shortcuts" disponibles. 

### Config file sample

Este es un caso completo y complejo:

```
{
  "config": {
    "dry": false
  },
  "environments": [
    "pwd"
  ],
  "templates": {
    "project": "myProject",
    "imageName": {
      "base": "${project}-base",
      "dev": "${project}-dev",
      "prod": "${project}-prod"
    },
    "build": "docker build -t",
    "run": "docker run --rm --init -d --name",
    "stop": "docker stop",
    "exec": "docker exec -it",
    "logs": "docker logs",
    "attach": "docker attach",
    "config": {
      "prod": "${run} ${imageName.prod} -it -p 80:80 -p 443:443",
      "dev": "${run} ${imageName.dev} -it -p 4200:4200 -p 49153:49153 -v /usr/src/server/node_modules -v ${def.cwd}:/usr/src/server -v yarn-cache:/home/node/yarn-cache -v npm-cache:/home/node/npm-cache"
    }
  },
  "shortcuts": {
    "base": {
      "build": "${build} ${imageName.base} -f Dockerfile-base",
      "run": "${run} ${imageName.base} -it ${imageName.base}",
      "exec": "${exec} ${imageName.base}",
      "enter": "${exec} ${imageName.base} ash",
      "stop": "${stop} ${imageName.base}"
		},
    "dev": {
      "build": "${build} ${imageName.dev} .",
      "run": "${config.dev} ${imageName.dev}",
      "start": "${exec} ${imageName.dev} yarn start",
      "serve": "${config.dev} ${imageName.dev} yarn start",
      "attach": "${attach} ${imageName.dev}",
      "exec": "${exec} ${imageName.dev}",
      "enter": "${exec} ${imageName.dev} ash",
      "stop": "${stop} ${imageName.dev}",
      "logs": "${logs} ${imageName.dev}"
    },
    "prod": {
      "build": "${build} ${imageName.prod} .",
      "run": "${config.prod} ${imageName.prod} ash",
      "start": "${exec} ${imageName.prod} node index",
      "serve": "${config.prod} ${imageName.prod}",
      "attach": "${attach} ${imageName.prod}",
      "exec": "${exec} ${imageName.prod}",
      "enter": "${exec} ${imageName.prod}",
      "stop": "${stop} ${imageName.prod}",
      "logs": "${logs} ${imageName.prod}"
    }
  }
}
```

---

# contributing

Si queres colaborar con este proyecto, podes hacerlo con feedback, reporte de issues o desarrollo de features, pull requests **son bienvenidos!**

Luego de bajar el repo, instalar "devDependecies" las unicas que tienen son de unit test :)

`npm install` or `yarn`

`npm t`: Ejecuta los test con un hermoso "nyan cat"

![](imgs/nyancat.jpg) 

`npm run coverage`: Debe ser el 100%, minimo aceptado: 98%.

![](imgs/coverage.jpg)

---
