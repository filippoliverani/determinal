# Determinal

![A terminal window with a prompt that reads determinal, in Catppuccin Mocha colors](determinal.jpeg)

Catppuccin Mocha for Ghostty and iTerm2 on macOS, set up with one command.

It gives both terminals the Catppuccin Mocha theme, font size 18 and new windows of 80 by 25 cells, with a silent bell. [`ghostty/config`](ghostty/config) has every Ghostty setting and [`iterm2/determinal.json`](iterm2/determinal.json) every iTerm2 one.

## Install

You need macOS with [Homebrew](https://brew.sh) and git.

```
curl -fsSL https://raw.githubusercontent.com/filippoliverani/determinal/main/bootstrap | bash
```

That sets up both terminals. To set up only one, name it:

```
curl -fsSL https://raw.githubusercontent.com/filippoliverani/determinal/main/bootstrap | bash -s -- ghostty
curl -fsSL https://raw.githubusercontent.com/filippoliverani/determinal/main/bootstrap | bash -s -- iterm2
```

[`bootstrap`](bootstrap) clones this repo to `~/.determinal`, or pulls the latest version if the clone exists. Then, for Ghostty:

1. It installs Ghostty with `brew install --cask ghostty`.
2. It links `~/.config/ghostty/config.ghostty` to `~/.determinal/ghostty/config`. If you set `XDG_CONFIG_HOME`, the link goes in `$XDG_CONFIG_HOME/ghostty`.

For iTerm2:

1. It installs iTerm2 with `brew install --cask iterm2`.
2. It links `~/Library/Application Support/iTerm2/DynamicProfiles/determinal.json` to `~/.determinal/iterm2/determinal.json`. See [iTerm2](#iterm2).

To clone somewhere else, set `DETERMINAL_PATH` for the shell that runs the script: `curl ... | DETERMINAL_PATH="$HOME/code/determinal" bash`. The links then point there.

If you already have a `config` or `config.ghostty` file in the Ghostty directory, `bootstrap` renames it with a `.backup` suffix and overwrites any earlier backup of the same name. If your `config.ghostty` is a symlink, `bootstrap` replaces it without a backup.

## iTerm2

The link adds a profile named `Determinal` next to your own profiles and changes nothing else in iTerm2. Pick it in Settings > Profiles, and choose Other Actions > Set as Default to use it for new windows. It uses Menlo, which ships with macOS. A `determinal.json` already in iTerm2's `DynamicProfiles` folder is replaced without a backup.

## Update

Run the install command again, then press `cmd+shift+,` in Ghostty to reload the configuration. Restart iTerm2 to load a changed profile.

## Test

```
test/bootstrap
```

The test runs `bootstrap` in a temporary home directory with `git` and `brew` stubbed, so it installs nothing. It needs Ghostty in `/Applications`, or `GHOSTTY_BIN` set to the path of the `ghostty` binary, and ends with `failures: 0` when every check passes. GitHub Actions runs `shellcheck` on every push to `main` and on pull requests. The test itself has a `Test` workflow that you start by hand from the Actions tab.

## License

MIT. See [`LICENSE`](LICENSE).
