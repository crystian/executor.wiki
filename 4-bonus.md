# Bonus track

[ english ![](imgs/en.png) ] [ [spanish ![](imgs/sp.png) ](4-bonus-es) ]

* If it does not found a shortcut and it is configured, it will show the available shortcuts. 

### Config file sample

This is a full and complex case: 
```
{
  "dry": true,
  "useColors": true,
  "showCommand": false,
  "showTime": true,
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
      "prod": "${imageName.prod} -it -p 80:80 -p 443:443",
      "dev": "${imageName.dev} -it -p 4200:4200 -p 49153:49153 -v /usr/src/server/node_modules -v ${def.cwd}:/usr/src/server -v yarn-cache:/home/node/yarn-cache -v npm-cache:/home/node/npm-cache"
    }
  },
  "shortcuts": {
    "base": {
      "build": "${build} ${imageName.base} . -f Dockerfile-base",
      "run": "${run} ${imageName.base} -it ${imageName.base}",
      "exec": "${exec} ${imageName.base}",
      "enter": "${base.exec} sh",
      "stop": "${stop} ${imageName.base}"
    },
    "dev": {
      "build": "${build} ${imageName.dev} .",
      "run": "${run} ${config.dev} ${imageName.dev}",
      "start": "${exec} ${imageName.dev} yarn start",
      "serve": "${run} ${config.dev} ${imageName.dev} yarn start",
      "attach": "${attach} ${imageName.dev}",
      "exec": "${exec} ${imageName.dev}",
      "enter": "${dev.exec} ash",
      "stop": "${stop} ${imageName.dev}",
      "logs": "${logs} ${imageName.dev}"
    },
    "prod": {
      "build": "cd dist && ${build} ${imageName.prod} .",
      "run": "${run} ${config.prod} ${imageName.prod} sh",
      "start": "${exec} -d ${imageName.prod} node index",
      "serve": "${run} ${config.prod} ${imageName.prod}",
      "exec": "${exec} ${imageName.prod}",
      "enter": "${prod.exec} ash",
      "stop": "${stop} ${imageName.prod}",
      "logs": "${logs} ${imageName.prod}"
    }
  }
}
```

[ [prev](3-configuration) ][ [next](5-contributing) ]
