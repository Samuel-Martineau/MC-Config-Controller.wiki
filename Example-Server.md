You can see an example server [here](https://github.com/Samuel-Martineau/MC-Config-Controller/tree/master/example-server). It only contains the configuration, so execute the `config-controller` file to finish the generation.
```
example-server
├── cache
├── config
│   ├── servers
│   │   ├── lobby
│   │   │   └── config.json
│   │   ├── test
│   │   │   └── config.json
│   │   └── waterfall
│   │       ├── config.json
│   │       └── config.yml
│   ├── templates
│   │   └── base-server
│   │       ├── config.json
│   │       ├── eula.txt
│   │       ├── paper.yml
│   │       ├── server.properties
│   │       ├── spigot.yml
│   │       └── test.json
│   └── variables.json
└── servers
    ├── lobby
    │   ├── eula.txt
    │   ├── paper.yml
    │   ├── server.properties
    │   ├── spigot.yml
    │   └── test.json
    ├── test
    │   ├── eula.txt
    │   ├── paper.yml
    │   ├── server.properties
    │   ├── spigot.yml
    │   └── test.json
    └── waterfall
        └── config.yml
```