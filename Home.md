# eXecutor

[ english ![](imgs/en.png) ] [ [spanish ![](imgs/sp.png) ](Home-es) ] 

## Extended version

Continuing with [TL;DR](https://github.com/crystian/executor/blob/master/README.md):

This tool has several beautiful features that should save lots of typing (and typos) what really matters by the end of the day, but the greatest value is you can share it with your team and the same place: "the repo".

**Notes:** The samples that I used were with [docker](https://www.docker.com), but this tool is not only for it, it is for all you can do on your console.

## Concepts

Concepts that will be mentioned in this documentation:

* **Tool:** This software, the command "`x`".
* **CWD:** Current Working Directory.
* **Command:** A program that you can send arguments.  
* **Console:** "window" where you can run the commands.
* **CLI:** [Command line Interface](https://en.wikipedia.org/wiki/Command-line_interface) "Runnable" program on the console.
* **Template:** Generally is a text with static and dynamic parts which will be replaced at runtime.
* **Interpolate**: Process that replace variables for values.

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


[ prev ][ [next](1-why) ]
