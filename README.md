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

## Cannot add marketplace "sergios-tech"

The full message is:

```text
Cannot add marketplace "sergios-tech": its source doesn't match its extraKnownMarketplaces entry in user or managed settings; add it from the source that entry lists, or change the entry.
```

You already have this marketplace from its older address, `sergios-tech/code-display`, usually because of Code Display. Both addresses use the name `sergios-tech`, and only one address per name is accepted. Close the dialog with Esc and install without `--marketplace`:

```text
/plugin marketplace update sergios-tech
/plugin install sergios-tech@sergios-tech
/reload-plugins
```

You can keep the older address: both offer the same plugins in the same versions. If the plugin is already installed, there is nothing to install: type `/sergios-tech:` and see whether the skills appear.

To switch to the new address anyway, remove the old marketplace first. **That also uninstalls every plugin that came from it, Code Display included, and deletes their saved options.**

```text
/plugin marketplace remove sergios-tech
/plugin marketplace add sergios-tech/plugins
/plugin install sergios-tech@sergios-tech
```

If you use Code Display, install it again: `/plugin install st-code-display@sergios-tech`.

## Problems

Problems with a plugin belong in the issues of its own repository.

## License

[MIT](LICENSE)
