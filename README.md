# Plugins from Sergio's Tech

The marketplace for all plugins of [Sergio's Tech](https://sergiotech.com). This repository holds only the list; each plugin has a repository of its own.

| Plugin | What it does | Install |
|---|---|---|
| [`sergios-tech`](https://github.com/sergios-tech/sergios-tech-coder-plugin) | 18 skills from the first idea to a reviewed, tested pull request, and a loop that works through a whole batch after one approval | `/plugin install sergios-tech --marketplace sergios-tech/plugins` |
| [`st-code-display`](https://github.com/sergios-tech/code-display) | A live, read-only dashboard for your coding session | `/plugin install st-code-display --marketplace sergios-tech/plugins` |

If your version doesn't know `--marketplace` yet, do it in two steps:

```
/plugin marketplace add sergios-tech/plugins
/plugin install sergios-tech@sergios-tech
```

**Have you installed one of these plugins before?** Then you may already have this marketplace, added from `sergios-tech/code-display`. Both lists have the same name and the same plugins, so keep the one you have and leave out `--marketplace`:

```
/plugin install sergios-tech@sergios-tech
```

Problems with a plugin belong in the issues of its own repository.

## License

[MIT](LICENSE)
