# dstack

dstack packages the poteto-mode workflow as editable skills and agents for Codex and Claude Code. It is a fork of [pstack](https://github.com/michael-denyer/pstack-claude).

## Install

### Codex

```sh
codex plugin marketplace add https://github.com/danielsvens/dstack.git
codex plugin add dstack@dstack
```

In a new session, invoke `$dstack:poteto-mode`. To update, refresh the marketplace and install the new version:

```sh
codex plugin marketplace upgrade dstack
codex plugin add dstack@dstack
```

### Claude Code

```sh
claude plugin marketplace add https://github.com/danielsvens/dstack.git
claude plugin install dstack@dstack
```

In a new session, invoke `/dstack:poteto-mode`. To update:

```sh
claude plugin marketplace update dstack
claude plugin update dstack@dstack
```

Start a new session after updating either client.

## Develop locally

From the repository root, register the checkout as a local marketplace to try edits before releasing:

```sh
codex plugin marketplace add .
codex plugin add dstack@dstack
```

In Claude Code, use `claude plugin marketplace add .` and `claude plugin install dstack@dstack`.

## Edit the workflow

- Edit [poteto-mode](plugins/pstack/skills/poteto-mode/SKILL.md) and its [playbooks](plugins/pstack/skills/poteto-mode/playbooks/) to change when a step runs.
- Add a folder under [skills](plugins/pstack/skills/) with a `SKILL.md` containing `name` and `description` frontmatter. Link to it from the workflow step that should use it.
- Edit the Markdown files in [agents](plugins/pstack/agents/) to change how delegates work. The [Codex mapping](plugins/pstack/skills/poteto-mode/references/codex-tools.md#subagent-policy) explains how Codex delegates receive those instructions.

After editing, remove and re-add the local plugin in your client, then open a fresh session. Bun is used by optional helpers such as the PR watcher.

## Release

Set the same new version in the [Codex manifest](plugins/pstack/.codex-plugin/plugin.json) and the [Claude Code manifest](plugins/pstack/.claude-plugin/plugin.json). Commit the changes and publish them to the Git branch users install from. Both marketplaces load the plugin directly from that repository.

## License

MIT. [License](LICENSE) and [upstream notices](NOTICE.md).
