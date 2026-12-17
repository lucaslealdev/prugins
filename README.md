# prugins

A marketplace of Claude Code plugins.

## Install the marketplace

Inside Claude Code:

```
/plugin marketplace add lucaslealdev/prugins
```

## Plugins

### prugin-front

Front-end interaction and UX rules that Claude follows automatically whenever it builds a web page, dashboard, system UI or HTML artifact: motion budget by frequency of use, reduced motion, light focus styles, toggles, menus, modals, lists, toasts, skeleton loading, helpful errors, obvious selection, explained disabled buttons, safe destructive actions, teaching empty states, scroll restoration and readable line length.

```
/plugin install prugin-front@prugins
```

Update later with `/plugin marketplace update prugins`.

The rules live in [`plugins/prugin-front/skills/frontend-rules/SKILL.md`](plugins/prugin-front/skills/frontend-rules/SKILL.md). A working demo of every rule is online at **https://lucaslealdev.github.io/prugins/** (source: [`demo.html`](plugins/prugin-front/skills/frontend-rules/demo.html)).

#### Manual install (without the plugin system)

Copy the skill folder into your skills directory:

```
cp -r plugins/prugin-front/skills/frontend-rules ~/.claude/skills/
```

## Adding more plugins

Create `plugins/<name>/` with a `.claude-plugin/plugin.json`, then add an entry to `.claude-plugin/marketplace.json` with `"source": "./plugins/<name>"`.

## License

MIT
