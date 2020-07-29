> You this add inheritance in your server network. You can extend [templates](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/How-to-Configure-a-Template) or/and [servers](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server) from templates and servers.

1. Go to the `servers` folder in the `config` folder
2. Choose the server want to create variables for *(if you have not setup any server, see [Configure a Server](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server))*
3. Go in its `config.json` file
4. Add the `extends` field
5. You can now extend the servers/templates needed

It should look something like this:
```
{
  ...
  "extends": ["Base Server"]
}
```