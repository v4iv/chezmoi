# Dotfiles (Chezmoi)

Personal macOS dotfiles and application configurations managed with [chezmoi](https://www.chezmoi.io/).

## What's Managed

* **Shell & CLI:** `~/.zshrc`, `~/.p10k.zsh`, `~/.tmux.conf`, `~/.gitconfig`, `~/.Brewfile`
* **App configs (`~/.config/`):**
  * `bat` (config + Catppuccin Mocha theme)
  * `btop`
  * `cava` (config, shaders, themes)
  * `eza`
  * `figlet` (custom font)
  * `ghostty` (config, shaders, custom icon, auto theme)
  * `helix` (config, languages, cyberpunk theme)
  * `nvim` (`init.lua` + `lua/coffee/**`; `lazy-lock.json` is intentionally ignored via `.chezmoiignore`)
  * `pet` (`snippet.toml`, `0700` directory permissions)
  * `yazi` (`package.toml`, `theme.toml`, Catppuccin Mocha flavor)

## Fresh Machine Setup

1. **Install Homebrew:**
   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **Install chezmoi and apply dotfiles:**
   ```sh
   brew install chezmoi
   chezmoi init --ssh v4iv/chezmoi --apply
   ```
   *(Or over HTTPS: `chezmoi init v4iv/chezmoi --apply`.)*

3. **Install Homebrew taps, formulae, and casks:**
   ```sh
   brew bundle --file=~/.Brewfile
   ```

4. **Install Tmux Plugin Manager (TPM):**
   ```sh
   git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
   ```

5. **Install Oh My Zsh, Powerlevel10k, and Zsh plugins:**
   ```sh
   sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

   git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
     "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"

   git clone https://github.com/zsh-users/zsh-completions.git \
     "${ZSH_CUSTOM:-${ZSH:-$HOME/.oh-my-zsh}/custom}/plugins/zsh-completions"

   git clone https://github.com/Aloxaf/fzf-tab \
     "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/fzf-tab"

   git clone https://github.com/zsh-users/zsh-autosuggestions \
     "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-autosuggestions"

   git clone https://github.com/zdharma-continuum/fast-syntax-highlighting.git \
     "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/fast-syntax-highlighting"

   git clone https://github.com/romkatv/zsh-defer.git \
     "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-defer"
   ```

6. **Post-install:**
   ```sh
   bat cache --build
   tmux source ~/.tmux.conf
   source ~/.zshrc
   ```

## Daily Workflow

* **Edit a managed file:** `chezmoi edit ~/.zshrc` (then `chezmoi apply`)
* **Pull local changes back into chezmoi:** `chezmoi re-add` (useful after `btop` or Ghostty updates its config)
* **Update `~/.Brewfile` (Homebrew only):**
  ```sh
  brew bundle dump --no-vscode --no-go --no-npm --file=~/.Brewfile --force
  chezmoi re-add ~/.Brewfile
  ```
* **Preview & apply updates from Git:** `chezmoi diff` / `chezmoi update`
* **Open source repo:** `chezmoi cd`
