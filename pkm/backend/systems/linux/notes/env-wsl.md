---
pkm_id: "n_1a2a693f065"
---

# WSL上的linux配置

wsl上屏蔽windows上的配置

```shell
# wsl的shell上执行：
printf "\n[interop]\nappendWindowsPath = false\n" | sudo tee -a /etc/wsl.conf
# windows上重启wsl
wsl --shutdown
```

python使用pixi，其余都是用[mise](mise.md)

```shell
curl -fsSL https://mise.run | sh

echo '~/.local/bin/mise activate fish | source' >> ~/.config/fish/config.fish source ~/.config/fish/config.fish
```

使用mise安装java

```shell
mise use --global java@21 maven@latest
```

使用mise安装node

```shell
mise use --global node@lts
```