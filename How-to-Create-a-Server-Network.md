## Linux & MacOS

1. Go into your server forder where you put the config controller *(See [How to Install](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/How-to-Install))*
2. Run the config controller with the `--path` or `-p` argument set to `.` and the `--verbose` or `-v` flag to enable verbose mode.
    - On *Linux* and *MacOS*, this will look like `./config-controller -p . -v`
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