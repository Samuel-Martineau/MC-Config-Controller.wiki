> Each time you run the `config-controller` or `config-controller.exe` file to generate/regenerate the configuration for your server, all the files/folders in your `servers` folder (not the one in the `config` folder) except the required `.jar` files will be deleted. This property is to specify all the other files that need to be kept. Note that files that are in the configuration will still override the files listed in `keepFiles` that are in `<serverNetworkFolder>/servers/<serverID>`.

1. Go to the `config.json` file of your server/template _(if you have not setup any server or any template, see [Configure a Server](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server) or [Configure a Template](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Template))_
2. Add the `keepFiles` field
3. You can now list the paths of the files you want keep for that server/template only in a Array format

It should look something like this:

```json
{
  ...
  "keepFiles": ["relative/path/to/file"]
}
```
