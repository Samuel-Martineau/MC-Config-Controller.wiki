## Linux & MacOS

1. Go into your server forder where you put the `config-controller` file *(See [How to Install](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/How-to-Install))*
2. Run the `config-controller` file with `--path` or `-p` argument set to `.` and the `--verbose` or `-v` flag to enable verbose mode. This should look something like this:
```bash
./config-controller -p . -v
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
4. 🎉🥳🎉 You're now done! 🎉🥳🎉
## Windows
1. Go into your server forder where you put the `config-controller.exe` file *(See [How to Install](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/How-to-Install))*
2. Run the `config-controller.exe` file with `--path` or `-p` argument set to `.` and the `--verbose` or `-v` flag to enable verbose mode. This should look something like this:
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

<div align="middle"><h1>🎉🥳🎉 You're now done! 🎉🥳🎉</h1></div>

[**< Previous Step**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Installation)

[**See example**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server)