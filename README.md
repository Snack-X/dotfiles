# Snack Dotfiles

## Setup

### 1. Shell (zsh + oh-my-zsh)

- Install and setup zsh
  - https://github.com/ohmyzsh/ohmyzsh/wiki/Installing-ZSH
  - Set as default shell: `$ chsh -s $(which zsh)`
- Install oh-my-zsh
  - https://github.com/ohmyzsh/ohmyzsh/wiki


### 2. mise

https://mise.jdx.dev/installing-mise.html

```sh
# temporary activation
#
# normally this should go into .zshrc
# but it will be overwritten anyway

$ eval "$(mise activate zsh)"
```

### 3. chezmoi

https://www.chezmoi.io/install/

```sh
$ mise use --global chezmoi

$ chezmoi init --ssh Snack-X
```

Create and fill `~/.config/chezmoi/chezmoi.toml`

```toml
[data.tmux]
hostname = ""
hostname_short = ""

[data.ssh]
github_identity_file = ""
gitlab_identity_file = ""

[data.git.user]
name = ""
email = ""
```

```sh
$ chezmoi apply
```

## Customization

### oh-my-zsh

#### `~/.zshrc.before`

Executed before loading oh-my-zsh. Example:

```zsh
# CachyOS: system omz + custom zsh override
ZSH="/usr/share/oh-my-zsh"
export ZSH_CUSTOM="$HOME/.oh-my-zsh"

# tmux plugin: disable autostart for specific environment
if [[ $ZSH_TMUX_AUTOSTART == true ]]; then
    if [[ -n $CLAUDE_AGENT_SDK_VERSION || -n $ORCA_APP_VERSION ]]; then
        ZSH_TMUX_AUTOSTART=false
    fi
fi
```

#### `~/.zshrc.after`

Executed after loading oh-my-zsh. Example:

```zsh
# extending $PATH
export PATH="$PATH:..."

# alias
alias foo="bar"

# Ghostty: integration
if [[ -n $GHOSTTY_RESOURCES_DIR ]]; then
    source "$GHOSTTY_RESOURCES_DIR"/shell-integration/zsh/ghostty-integration
fi
```

### mise

#### `~/.config/mise/config.local.toml`

Machine-specific settings go here.

#### `~/.config/mise/conf.d/tools.toml`

Machine-specific tool definitions go here. `mise use -g something` will update this file.
