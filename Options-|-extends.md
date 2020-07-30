> You can use this add inheritance to your server network. [Templates](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Template) and [servers](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server) can extend other templates.


1. Go to the `config.json` file of your server/template *(if you have not setup any server or any template, see [Configure a Server](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server) or [Configure a Template](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Template))*
2. Add the `extends` field
3. You can now extend the templates needed using the templates' names in an Array format

It should look something like this:
```json
{
  ...
  "extends": ["Server Name"]
}
```

### More details
As servers can extend templates and templates can extend other templates, a tree of `extends` is created. The below GIF shows how the tree is flatten.

![ExtendsTreeFlattener.gif](https://raw.githubusercontent.com/Samuel-Martineau/MC-Config-Controller/master/images/ExtendsTreeFlattener.gif)

This is the order in which the `config-controller` or `config-controller.exe` file will proceed to generate the servers. **Important remarks:**
- The elements that are more to the right in the `extends` option are more prioritized than the elements on the left
- The child elements are less prioritized than their parent element
- This means that the last element (which is the server configuration itself) will override the value of the elements that came before (which are templates)