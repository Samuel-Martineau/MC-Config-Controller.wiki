## Linux & MacOS

1. Go into your server forder where you put the `config-controller` file *(if you have not installed the `config-controller` file, see [Installation](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Installation))*
2. Run the `config-controller` file with `--path` or `-p` argument set to `.` and the `--verbose` or `-v` flag to enable verbose mode in *terminal*. This should look something like this:
```bash
./config-controller -p . -v
```
3. This should generate a folder structure like this:
```
.
├── cache/
├── config/
│   ├── servers/
│   ├── templates/
│   └── variables.json
├── config-controller
└── servers/
```
4. You can now start configuring servers and templates!

## Windows
1. Go into your server forder where you put the `config-controller.exe` file *(if you have not installed the `config-controller.exe` file, see [Installation](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Installation))*
2. Run the `config-controller.exe` file with `--path` or `-p` argument set to `.` and the `--verbose` or `-v` flag to enable verbose mode in *powershell*. This should look something like this:
```powershell
config-controller.exe -p . -v
```
3. This should generate a folder structure like this:
```
.
├── cache/
├── config/
│   ├── servers/
│   ├── templates/
│   └── variables.json
├── config-controller
└── servers/
```
4. You can now start configuring servers and templates!


[**< Previous Step**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Installation)
&emsp; &emsp;
[**Next Step >**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server)