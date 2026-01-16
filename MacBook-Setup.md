Start by cloning the repository and installing packages.

```sh
git clone https://github.com/chen1plus/dotfiles.git ~/.config/dotfiles
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
/opt/homebrew/bin/brew bundle install --file ~/.config/dotfiles/osx/Brewfile --verbose
```

Enable Touch ID for `sudo` and register the fish shell.

```sh
sudo cp ~/.config/dotfiles/osx/etc/pam.d/sudo_local /etc/pam.d/sudo_local
sudo cp ~/.config/dotfiles/osx/etc/shells /etc/shells
```

Change default shell and reboot.

```sh
chsh -s /opt/homebrew/bin/fish
```

(Optional) Install fish plugins.

```sh
fisher install jethrokuan/z
fisher install jorgebucaran/autopair.fish
fisher install patrickf1/fzf.fish
fisher install pure-fish/pure
```

Create the local configuration file.

```sh
cd ~/.config/dotfiles
cat <<EOF >.dotter/local.toml
includes = [".dotter/base/osx.toml", ".dotter/ui/mba15.toml"]
packages = ["fish", "ghostty", "git", "zed", "zellij"]
EOF
```

Apply all configurations.

```sh
dotter deploy
```