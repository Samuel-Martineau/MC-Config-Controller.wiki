## How to use variables in configuration files

The configuration files use the [Liquid template engine](https://shopify.github.io/liquid/) to add the variables in. You can use its syntax in any configuration file you need to have dynamic values. There are 3 types of variables you can access:

| Name              | Variable object location              |                                       Description |
| :---------------- | ------------------------------------- | ------------------------------------------------: |
| Server variables  | server.variables.variableName         |                             Server only variables |
| Servers variables | servers[index].variables.variableName |                      Variables of all the servers |
| Global variables  | global.variables.variableName         | Variables accessible to all servers and templates |

Examples can be found in the [Example Server](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Example-Server)