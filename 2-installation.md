# Installation

[ english ![](imgs/en.png) ] [ [spanish ![](imgs/sp.png) ](2-installation-es) ]

### Requirements

* [Node/npm](https://nodejs.org)

### Global

The idea is installing it globally because you need to run it from `node_modules\.bin\x` that it will not be a shortcut.

Installing globally with npm or yarn:
* npm: `npm i -g --engine-strict executor`  
 (`i` === `install`)
* yarn: `yarn add global executor`

The executable ("x") should be exist on the [path](https://en.wikipedia.org/wiki/PATH_(variable)).

To test if it was installed, run on your console: `x hello`, without matter where you are, it should be a message like this:

![](imgs/hello-world.jpg)

### Executable

As you can see, the command is "`x`" and the shortcuts that are configured on the [configuration](3-configuration#configuration) file.  

Example: `x shortcut`

### Notes

This command ("`x`") is a CLI that run on the same context that it was called, so, it reads the files on the current folder where you run your commands. If there is not a configuration file, it will give you an error (exit code 1).

[ [prev](1-why) ][ [next](3-configuration) ]
