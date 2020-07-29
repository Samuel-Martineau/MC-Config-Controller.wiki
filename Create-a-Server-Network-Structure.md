> If at any point during the Quick Start you are confused, you can refer to the [**Example Server**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Example-Server)

## Linux & MacOS

1. Go into your server forder where you put the `config-controller` file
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

## Windows
1. Go into your server forder where you put the `config-controller.exe` file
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

[**< Previous Step**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Installation)
&emsp; &emsp;
[**Next Step >**](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Configure-a-Server)