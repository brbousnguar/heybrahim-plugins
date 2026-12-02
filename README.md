# heybrahim-plugins

**The Claude Code plugins I publish, in one marketplace.** Add it once, then install any of them by name.

## Install

In Claude Code:

```text
/plugin marketplace add brbousnguar/heybrahim-plugins
/plugin install vibetidy@heybrahim
```

The same from a terminal:

```bash
claude plugin marketplace add brbousnguar/heybrahim-plugins
claude plugin install vibetidy@heybrahim
```

To browse what it offers, type `/plugin` and open the Discover tab. A marketplace you add yourself doesn't refresh on its own: run `/plugin marketplace update heybrahim` to get new plugins and new versions, or turn on auto-update for it from the `/plugin` menu.

## Plugins

| Plugin | What it gives you |
|---|---|
| [vibetidy](https://github.com/brbousnguar/vibetidy) | `/vibetidy:readme` writes a README from verified repository facts and asks before writing it. `/vibetidy:issue-check` checks that a feature-sized change has an issue behind it, offers to open one with `gh`, and adds a changelog fragment. |

## How it works

`.claude-plugin/marketplace.json` is the whole marketplace: a name (`heybrahim`), an owner, and one entry per plugin that points at the plugin's own GitHub repository. Each plugin lives, and is versioned, in its own repository. This one only lists them.

To list a new plugin, add an entry to `plugins`, check it with `claude plugin validate .`, and open a pull request.

## License

MIT, see [LICENSE](LICENSE).
