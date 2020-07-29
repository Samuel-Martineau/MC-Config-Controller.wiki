> You can add variables which can be accessible in the configuration of your server or template.

## Server/Template variables

1. Go to the `config.json` file of your server/template *(if you have not setup any server or any template, see [Configure a Server](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server) or [Configure a Template](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Template))*
2. Add the `variables` field
3. You can now add the variables you want available for that server/template only in a JSON Object format (the keys are always Strings and the values can be *Strings*, *Ints* and *Booleans*) and use it in your configuration

It should look something like this:
```json
{
  ...
  "variables": {
    "variableName": "value"
  }
}
```

## Global variables
1. Create or go to the `variables.json` file under the `config` folder
2. You can now add the variables you want available for all servers/templates in a Map format and use it in your configuration


It should look something like this:
```json
{
  "variableName": "value"
}
```

1. Go to the `servers` folder in the `config` folder
2. Choose the server want to create variables for *(if you have not setup any server, see [Configure a Server](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server))*

## How to use variables in configuration files

The configuration files use the [Liquid template engine](https://shopify.github.io/liquid/) to add the variables in. You can use its syntax in any configuration file you need to have dynamic values. There are 3 types of variables you can access:

| Name              | Variable object location              |                                       Description |
| :---------------- | ------------------------------------- | ------------------------------------------------: |
| Server variables  | server.variables.variableName         |                             Server only variables |
| Servers variables | servers[index].variables.variableName |                      Variables of all the servers |
| Global variables  | global.variables.variableName         | Variables accessible to all servers and templates |

Examples can be found in the [Example Server](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Example-Server)