## Linux & MacOS

1. Go into your server forder where you put the `config-controller` file *(make sure you have done the [Installation](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Installation) and the [Configure a Server](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server) steps)*
2. Run the `config-controller` file with `--path` or `-p` argument set to `.`, the `--verbose` or `-v` flag to enable verbose mode and the `install` or `-i` flag to install the actual servers in a *terminal*. This should look something like this:
```bash
./config-controller -p . -v -i
```
3. This should install all the required `.jar` files and cache it/them to not download it/them again. You can now run the server!

## Windows
1. Go into your server forder where you put the `config-controller.exe` file *(make sure you have done the [Installation](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Installation) and the [Configure a Server](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server) steps)*
2. Run the `config-controller.exe` file with `--path` or `-p` argument set to `.`, the `--verbose` or `-v` flag to enable verbose mode and the `install` or `-i` flag to install the actual servers in the *powershell*. This should look something like this:
```powershell
config-controller.exe -p . -v -i
```
3. This should install all the required `.jar` files and cache it/them to not download it/them again. You can now run the server!

[**< Previous Step**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server)
&emsp; &emsp;
[**Next Step >**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Running-server)