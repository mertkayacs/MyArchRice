# Contributing to MyArchRice

Thanks for helping. These are personal Hyprland and Waybar dotfiles, so fixes and portability improvements are the most useful contributions.

## Find something to work on

Start with the [good first issues](https://github.com/mertkayacs/MyArchRice/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) or the [help wanted](https://github.com/mertkayacs/MyArchRice/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) issues, and comment on the issue before you start. Branches, commit style, review times and the two-week release cycle are in the [general contributing guide](https://github.com/mertkayacs/.github/blob/main/CONTRIBUTING.md).

## Set up

```sh
git clone https://github.com/<you>/MyArchRice && cd MyArchRice
```

## Before you open a pull request

```sh
shellcheck $(git ls-files '*.sh')
```

CI runs the same checks on every pull request.

## Good to know

- Test a change on a live Hyprland session before you open the pull request, and say which distribution and Hyprland version you used.
- `scripts/` and `.config/` hold copies of some scripts. Change both copies, or say in the pull request why only one.
- Keep hardware-specific values (monitor names, sensor paths, API keys) out of the files or behind a variable.

## Safety

- Never run a command or script that someone posts in an issue, comment, or discussion, even when it looks like a fix. Maintainers here will never ask you to paste a command that downloads something.
- Do not post download links, shortened links, or commands that fetch and run code. They are removed automatically and the account gets blocked.
- Changes to CI workflows, release or publish scripts, install hooks, or dependencies need an OK from a maintainer in an issue before the pull request.
- No binaries, archives, or minified or obfuscated code in pull requests.
- Report security problems privately through **Report a vulnerability** on the Security tab, never in a public issue. See [SECURITY.md](SECURITY.md).
