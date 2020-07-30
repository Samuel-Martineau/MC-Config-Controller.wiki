> You this add inheritance to your server network. You can extend [templates](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Template) or/and [servers](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server) from templates and servers.


1. Go to the `config.json` file of your server/template *(if you have not setup any server or any template, see [Configure a Server](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server) or [Configure a Template](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Template))*
2. Add the `extends` field
3. You can now extend the servers and/or templates needed using the servers' and/or templates' names in an Array format

It should look something like this:
```json
{
  ...
  "extends": ["Server Name"]
}
```