1. Go to the `servers` folder in the `config` folder
2. Create a folder which name is the ID of the server you want to create. It <ins>**must not**</ins> contain <ins>*capital letters*</ins>, <ins>*special characters*</ins> or <ins>*white spaces*</ins>
3. Go into that folder
4. Create a file named `config.json`
5. Put the following snippet in the file you just created, but replace:
    - `NAME` with the name of the server (you can use *capital letters*, *special characters* or *white spaces*)
    - `TYPE` with the type of server you want to create (either [**paper**](https://papermc.io/), [**waterfall**](https://papermc.io/downloads#Waterfall) or [**forge**](https://files.minecraftforge.net/))
    - `VERSION` with the wanted Minecraft version
```json
{
  "name": "NAME",
  "type": "TYPE",
  "version": "VERSION",
  "extends": [],
  "keepFiles": []
}
```
> The `config.json` file uses the [Liquid template engine](https://shopify.github.io/liquid/).

[**< Previous Step**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Create-a-Server-Network-Structure)
&emsp; &emsp;
[**Next Step >**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Finalizing-configuration)