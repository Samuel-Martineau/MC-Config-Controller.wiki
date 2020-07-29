## Without template

1. There should be a `server.jar` file in the server's "real" folder
2. Run that file with this command (Note that you need to have java installed):
```bash
java -Xmx1024M -Xms1024M -jar server.jar nogui
```
3. This should generate a few files and you will get an error
4. 

### Forge
1. Go in the `servers` folder (the one at the same level as the `config` folder) and look for the folder which name is the ID of your server *(if you have not downloaded the `.jar` files, see [Downloading .jar files](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Downloading-.jar-files))*
2. You will see the following files:
    - `forge-installer.jar` : To install the Forge configuration files
    - `mods/sponge-#.##.#-####-#.#.#-######.jar` : To the Forge server with the server network
3. Run the `forge-installer.jar` file with this command (Note that you need to have java installed):
```bash
java -Xmx1024M -Xms1024M -jar forge-installer.jar nogui
```

## With template



[**< Previous Step**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Downloading-.jar-files)
&emsp; &emsp;
[**See Example**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Example-Server)