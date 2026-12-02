# vibe2value Claude plugins

A Claude Code plugin marketplace from [vibe2value](https://vibe2value.com). Build with AI and trust what you make.

## Install

In Claude Code, add the marketplace, then install a plugin:

```
/plugin marketplace add vibe2value/claude-plugins
/plugin install decision-log@vibe2value
```

Update later with:

```
/plugin marketplace update vibe2value
```

## Plugins

### decision-log

Keeps a running log of the decisions you make while building with AI, and the reason for each one, in a `DECISIONS.md` at your project root.

There is nothing to start or configure. Once installed it records what you chose, what you chose it over and why, as it happens — with the reasons you actually gave marked apart from the ones the AI worked out for itself.

It works entirely on its own.

## Archived

`shape-build-launch` is archived. It guided building with AI through the shape+build+launch framework. It did its job: it shaped the thinking. The framework itself lives on at [vibe2value.com](https://vibe2value.com), free to read and usable with any AI chat. The plugin's code stays in [`archive/shape-build-launch`](archive/shape-build-launch) as the record. It is no longer in this marketplace.

## Adding a plugin to this marketplace

1. Create `plugins/<plugin-name>/.claude-plugin/plugin.json` with at least a `name`.
2. Put skills under `plugins/<plugin-name>/skills/<skill-name>/SKILL.md` (commands, agents and hooks are also supported).
3. Add an entry to the `plugins` array in `.claude-plugin/marketplace.json`, with `source` set to the relative path, for example `./plugins/<plugin-name>`.
4. Validate before pushing: `claude plugin validate .`
