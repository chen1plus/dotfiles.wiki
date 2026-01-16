Currently lacks system-level settings management.

```sh
cd ~/dotfiles
cat <<EOF >.dotter/local.toml
includes = [".dotter/base/linux.toml", ".dotter/ui/tuf15.toml"]
packages = ["dms", "fastfetch", "fish", "ghostty", "git", "niri", "zed", "zellij"]
EOF
```