## Paper & Waterfall

1. There should be a `server.jar` file in the server's folder in the `servers` folder
2. Run that file with this command (Note that you need to have java installed):
```bash
java -Xmx1024M -Xms1024M -jar server.jar nogui
```
3. This should generate a few files and you will see something like this in the console:
```
...
[##:##:## INFO]: You need to agree to the EULA in order to run the server. Go to eula.txt for more info.
[##:##:## INFO]: Stopping server
...
```
4. You need to go to the `eula.txt` file and accept it:
```
eula=false

# to

eula=true
```
5. Rerun the server.jar file
6. Wait for it to generate its files and stop the server using `Ctrl + C`
7. You can now transfer the files that do not change during the game to `serverNetworkFolder/config/servers/serverID`
8. You can specify the rest of the files/folders (like the `world` folder or a configuration file that can be modified in game) in the [keepFiles](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Options-%7C-keepFiles) option

## Forge

1. Go in the `servers` folder (the one at the same level as the `config` folder) and look for the folder which name is the ID of your server
2. You will see the following files:
    - `forge-installer.jar` : To install the Forge configuration files
    - `mods/sponge-#.##.#-####-#.#.#-######.jar` : To the Forge server with the server network
3. Run the `forge-installer.jar` file with this command (Note that you need to have java installed):
```bash
java -Xmx1024M -Xms1024M -jar forge-installer.jar nogui
```
7. You can now transfer the files that do not change during the game to `serverNetworkFolder/config/servers/serverID`
8. You can specify the rest of the files/folders (like the `world` folder or a configuration file that can be modified in game) in the [keepFiles](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Options-%7C-keepFiles) option

<br />
<div align="middle"><h1>🎉🥳🎉 You're now done! 🎉🥳🎉</h1></div>
<br />

[**< Previous Step**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Downloading-.jar-files)