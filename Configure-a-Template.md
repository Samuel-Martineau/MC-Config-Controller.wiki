1. Go to the `templates` folder in the `config` folder
2. Create a folder which name is the ID of the template you want to create. It <ins>**must not**</ins> contain <ins>*capital letters*</ins>, <ins>*special characters*</ins> or <ins>*white spaces*</ins>
3. Go into that folder
4. Create a file named `config.json`
5. Put the following snippet in the file you just created, but replace `NAME` with the name of the template:
```json
{
  "name": "NAME",
  "extends": [],
  "keepFiles": []
}
```
6. You can now use this template in the [`extends`](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Options-%7C-extends) property in the `config.json` file of your server

> The `config.json` file uses the [Liquid template engine](https://shopify.github.io/liquid/).