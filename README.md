# cdev-marketplace

Claude Code plugin marketplace serving the [CDev](https://github.com/elmayii/cdev) plugin.

Installs are pinned: the marketplace points at a tagged CDev release (`ref` + `sha`), never at
`main`, so an install always receives a published version.

## Install

```
/plugin marketplace add https://github.com/elmayii/cdev-marketplace.git
/plugin install cdev@cdev-marketplace
```

The HTTPS URL avoids SSH cloning (the `owner/repo` shorthand may clone over SSH, which fails
without keys or on restricted networks). If cloning still falls back to SSH, set
`CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` and retry.

Skills install namespaced: `/cdev:cdev`, `/cdev:bootstrap`, `/cdev:cdev-planner`,
`/cdev:ockham`, `/cdev:bootstrap-monorepo`, `/cdev:cdev-monorepo`,
`/cdev:cdev-monorepo-planner`.

## Update

```
/plugin marketplace update cdev-marketplace
```
