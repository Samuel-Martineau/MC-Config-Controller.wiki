## Server variables
1. Go to the `servers` folder in the `config` folder
2. Choose the server want to create variables for *(if you have not setup any server, see [Configure a Server](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server) or [Configure a Template](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Template))*
3. Go in its `config.json` file
4. Add the `variables` field
5. You can now add the variables you want available for that server only and use it in your configuration

It should look something like this:
```
{
  ...
  "variables": {
    "variableName": value
  }
}
```

## Global variables
1. Create or go to the `variables.json` file under the `config` folder
2. You can now add the variables you want available for all servers and use it in your configuration


It should look something like this:
```
{
  "variableName": value
}
```