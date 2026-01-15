First, install basic tools into `~/.local/bin`.

```sh
export PATH=~/.local/bin:"$PATH"
mkdir -p ~/.local/bin; cd ~/.local/bin
curl https://zyedidia.github.io/eget.sh | sh
eget --to=~/.local/bin SuperCuber/dotter
```

Clone the repository.

```sh
git clone https://github.com/chen1plus/dotfiles.git ~/dotfiles
```

Create the local configuration file.

```sh
cd ~/dotfiles
cat <<EOF >.dotter/local.toml
includes = [".dotter/base/sc.toml"]
packages = ["bash", "git", "sc", "zellij"]
EOF
```

Apply configurations and deploy packages.

> `eget-update` is a script which updates all packages.

```bash
dotter deploy; eget-update
```