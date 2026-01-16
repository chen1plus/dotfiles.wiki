Clone the repository.

```sh
git clone https://github.com/chen1plus/dotfiles.git ~/.config/dotfiles
```

While [aconfmgr](https://github.com/CyberShadow/aconfmgr) is used to manage packages, it currently lacks system-level configuration management.

> TODO: `aconfmgr` related instructions.

Create the local configuration file.

```sh
cd ~/.config/dotfiles
cat <<EOF >.dotter/local.toml
includes = [".dotter/base/linux.toml", ".dotter/ui/tuf15.toml"]
packages = ["dms", "fastfetch", "fish", "ghostty", "git", "niri", "zed", "zellij"]
EOF
```

Apply all configurations.

```sh
dotter deploy
```

(Optional) Install fish plugins.

```sh
fisher install jethrokuan/z
fisher install patrickf1/fzf.fish
```