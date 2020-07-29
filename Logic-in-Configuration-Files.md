Using the [`variables`](https://github.com/Samuel-Martineau/MC-Config-Controller/wiki/Options-%7C-variables) option, you add logic to your configuration. The configuration files use the [Liquid template engine](https://shopify.github.io/liquid/){:target="_blank"}. Here is an example:

##### config.json
```

```

##### server.properties
```
...
server-port={%server.port%}
...
```