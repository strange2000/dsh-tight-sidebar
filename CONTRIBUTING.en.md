# Contributing

[中文版 →](CONTRIBUTING.md)

This repository holds a single CSS skin, so the barrier to change is low. But it performs **surgery on someone else's UI**, so there are a few hard constraints — read them before you start; they save a lot of back-and-forth.

## Three checks before you commit

```bash
node scripts/validate-skin.mjs
```

Zero dependencies, no `npm install` needed. It checks: required files present, `skin.json` is valid JSON and its references resolve, CSS braces are balanced, and no debug leftovers remain.

Then confirm two things:

1. **You actually installed and tried it**: put the three files into `~/.dsh/skins/tight-sidebar/`, quit DSH completely and start it again (the desktop build has no page-refresh shortcut; F5 does nothing).
2. **Before/after screenshots**: one of each. Without a screenshot I cannot tell whether a selector change is genuinely correct or merely "happens to look right on your machine".

## Three hard constraints for the CSS

| Constraint | Why |
|---|---|
| **Do not touch colour, material or type** | This skin's remit is layout only. Remapping `--dsw-*` tokens forks the palette away from the official default and becomes unmanageable the moment the theme updates. |
| **Only take effect while the sidebar is expanded** | Every selector must be predicated on "no `[data-sidebar-collapsed]` on `body`". Otherwise the collapsed state gets an overflow bar. |
| **Do not stack `!important` to win the cascade** | Half of the fourteen dead ends across 37 iterations went that way. Change the cheaper-to-change ancestor instead of raising specificity. |

Before changing anything, read the versions that were overturned in [CHANGELOG.en.md](CHANGELOG.en.md) — most "new ideas" have already died there once, with the reason recorded.

## Granularity of a change

- **One PR changes one thing**: either the panel strip or the footer, not both at once. That keeps a bad change easy to revert and easy to localise.
- **Keep the version in step**: `version` in `skin/skin.json` must match the new entry in `CHANGELOG.md`, semantic versioning, three parts `x.y.z`.
- **CHANGELOG entry required**: even "tried it, it failed, rolled back" deserves a line — the record of dead ends is the most valuable part of this repository.

## Commit messages

Use `<type>: <one-line summary>`, with the type from this set:

```text
feat:     a new layout effect
fix:      a selector that is off-target / pushed out of view
docs:     documentation only
chore:    version bump, licence, workflow
revert:   roll back a change (say why in the body)
```

## Reporting a problem

Please use the templates under [New Issue](https://github.com/strange2000/dsh-tight-sidebar/issues/new/choose) — they ask for the DSH version, the skin version, a screenshot and any console errors.

**Do not skip the DSH version.** This skin depends on the sidebar's DOM structure, and an official release can invalidate a selector overnight. Without a version number I can only guess.

## Licence

Contributions are submitted under the repository's [MIT](LICENSE) licence.
