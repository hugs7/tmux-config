# Tmux Config

## Installation

Clone the repo to `~/.config/tmux-config`

```shell
git clone git@github.com:hugs7/tmux-config.git ~/.config/tmux-config
```

After cloning, create a symlink at `~/.config/tmux/tmux.conf` to the configuration file in this repo via

```shell
mkdir -p ~/.config/tmux
ln -s ~/.config/tmux-config/tmux.conf ~/.config/tmux/tmux.conf
```

Install TPM (Tmux Plugin Manager):

```shell
git clone https://github.com/tmux-plugins/tpm ~/.config/tmux/plugins/tpm
```

Start a session with `tmux`. If tmux is already running, reload the configuration instead:

```shell
tmux source-file ~/.config/tmux/tmux.conf
```

Inside tmux, press `Ctrl+b`, then `Shift+i` (capital `I`) to install the configured plugins, including `tmux-resurrect`. Cloning TPM alone does not install them.

## Save and restore sessions

- Save: press `Ctrl+b`, then `Ctrl+s`.
- Restore the last save: press `Ctrl+b`, then `Ctrl+r`.
