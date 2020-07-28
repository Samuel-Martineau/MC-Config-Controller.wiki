1. Go to the `servers` folder in the `config` server
2. Create a folder which name is the `ID` of the server you want to create. It **must not** contain *capital letters*, *special characters* or *white spaces*
3. Go into that folder
4. Create a file named `config.json`
5. Put the following snippet in the file you just created, but replace `NAME` with the name of the server, `TYPE` with the type of server you want to create (either [**paper**](https://papermc.io/), [**waterfall**](https://papermc.io/downloads#Waterfall) or [**forge**](https://files.minecraftforge.net/)) and `VERSION` with the Minecraft version of your server.
```json
{
  "name": "NAME",
  "type": "TYPE",
  "version": "VERSION",
  "extends": []
}
```

[**< Previous Step**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/How-to-Create-a-Server-Network)
&emsp; &emsp;
[**Next Step >**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/How-to-Configure-a-Template)