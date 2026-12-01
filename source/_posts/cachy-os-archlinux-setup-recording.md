---
title: Cachy OS(ArchLinux) 入坑记录
toc: true
date: 2026-03-10 19:55:11
categories: ['最佳实践']
tags:
  - linux
  - cachyos
---

最近决定把自己的桌面操作系统换成 Linux，做个入坑记录。我之前有十几年Linux server和几年Mac OS的使用经验，所以这次入坑也算有些基础。

我选择的Linux发行版是 [Cachy OS](https://cachyos.org/)，它是一个基于ArchLinux的发行版。之所以选择它，一方面是想体验下 ArchLinux 的滚动更新策略，我喜欢保持系统最新；一方面是听说它对于显卡驱动和性能优化做的比较好，最后是它默认使用了 plasma 桌面环境。

<!-- more -->

## 1. 安装Cachy OS

### 1.1. 制作启动盘。

我下载了 Cachy OS 的 ISO 镜像文件，然后使用 [balena etcher](https://www.balena.io/etcher/) 工具将其写入 USB 启动盘。

> 注: 如果官方镜像下载速度较慢，也可以从 [中科大镜像站](https://mirrors.ustc.edu.cn/) 下载。


### 1.2. 安装Cachy OS

插入 USB 启动盘，重启电脑，进入 BIOS 设置，将启动顺序设置为 USB 启动盘优先。需要注意一点，必须**关闭 Secure Boot**。
关于 BIOS 设置，各品牌的电脑可能有不同的设置方法，这里就不展开了。

然后按照 Cachy OS 的安装向导进行安装即可。


## 2. 包管理器

### 2.1. 配置镜像源

Cachy OS 默认配置下选不到国内镜像（同步延迟阈值只有 2.7 小时，nju / ustc 基本都被过滤），放宽到 48 小时：

```sh
sudo tee /etc/conf.d/cachyos-rate-mirrors.env >/dev/null <<'EOF'
RATE_MIRRORS_MAX_DELAY=172800
EOF
```

重新生成镜像列表（原文件备份为 `*-backup`），国内源应排在最前面：

```sh
sudo cachyos-rate-mirrors

# 验证
tail -n 3 /etc/pacman.d/mirrorlist /etc/pacman.d/cachyos-mirrorlist /etc/pacman.d/cachyos-v3-mirrorlist
```

> 不要在这个文件里设 `RATE_MIRRORS_ENTRY_COUNTRY=CN`，反而会让国内源调优失效并把 CDN77 插到第一行。

### 2.2. pacman 包管理器

```sh
# 核心更新 / 安装 / 卸载：
## 更新
sudo pacman -Syu
## 安装
sudo pacman -S 包名
## 卸载
sudo pacman -Rns 包名

# 查询关键命令：
## 搜仓库
pacman -Ss 关键词
## 查已装包信息
pacman -Qi 包名
## 查文件归属
pacman -Qo 文件名

# 清理维护：
## 清缓存
sudo pacman -Sc
## 查孤立包
pacman -Qdt
## 删孤立包
sudo pacman -Rns $(pacman -Qdtq)
```

### 2.3. paru (AUR 助手)

Cachy OS 默认安装了 paru 作为 AUR 助手

```sh
# 安装软件
paru -S 包名
# 搜索软件
paru -Ss 关键词
# 更新系统（官方 + AUR）
paru -Syu
# 仅更新 AUR 包
paru -Sua
# 卸载软件
paru -Rns 包名
```

### 2.4. Flatpak (可选)

```sh
# 安装 Flatpak
sudo pacman -S flatpak

# 配置 flathub 镜像
sudo flatpak remote-modify flathub --url=https://mirror.sjtu.edu.cn/flathub

# 查看已配置的 flatpak 远程仓库
flatpak remotes

# 搜索 flatpak 应用
flatpak search 关键词

# 安装 flatpak 应用
flatpak install flathub 应用名
```


## 3. 配置中文输入法

Cachy OS 默认使用了 plasma 桌面环境，所以我需要配置输入法。我选择了 [fcitx5](https://fcitx-im.org/wiki/Fcitx5) 作为输入法框架，[fcitx5-rime](https://github.com/fcitx/fcitx5-rime) 作为 Rime 输入法。

> 参考 [fcitx5 中文输入法配置](https://wiki.archlinuxcn.org/wiki/Fcitx_5)

### 3.1. 安装

```sh
sudo pacman -S fcitx5-rime fcitx5-configtool
paru -S rime-ice-pinyin-git
```
### 3.2. 配置fcitx5

用 Wayland 输入法协议，首先退出正在运行的 Fcitx 5 进程，前往"系统设置 > 输入与输出 > 键盘 > 虚拟键盘"，选择 "Fcitx 5 Wayland 启动器"。

### 3.3. 配置 Rime 输入法

1) 初始化配置文件

```sh
rm -r ~/.local/share/fcitx5/rime
mkdir -p ~/.local/share/fcitx5/rime
touch ~/.local/share/fcitx5/rime/default.custom.yaml
```

2) 编辑 `~/.local/share/fcitx5/rime/default.custom.yaml`，写入：

```yaml
patch:
  # 这里的 rime_ice_suggestion 为雾凇方案的默认预设
  __include: rime_ice_suggestion:/
```

3) 部署

右键点击 Fcitx5 托盘图标 → 点击输入法图标打开二级菜单 → 点击「重新部署」（英文界面为 Deploy）

也可以用命令行触发重新部署：

```bash
dbus-send --session --print-reply --dest=org.fcitx.Fcitx5 /controller org.fcitx.Fcitx.Controller1.SetConfig string:"fcitx://config/addon/rime/deploy" variant:string:""
```

等待部署完成，右键点击 Fcitx5 托盘图标 → 点击输入法图标选择「雾凇拼音」

### 3.4. 一些输入法的兼容配置

**xwayland 应用的输入法配置**
`~/.config/fish/conf.d/fcitx5.fish`

```fish
set -x XMODIFIERS "@im=fcitx"
```

## 4. 上网代理

```sh
# install clash verge rev

paru -S clash-verge-rev-bin
# 如果使用 clash tun 模式，虚拟网卡名为 Meta，还需要在防火墙放行
sudo ufw allow in on Meta  # ifconfig 查看虚拟网卡名
```

## 5. 常用工具

### 5.1. microsoft edge
```sh
paru -S microsoft-edge-stable-bin
```

### 5.2. git
```sh
# 补充git相关工具
sudo pacman -S git-lfs

# git credential
paru -S git-credential-manager-bin
git-credential-manager configure
git config --global credential.credentialStore secretservice

# 基本配置
git config --global user.name "Your Full Name"
git config --global user.email "you@email.com"
git config --global core.editor "vim"
git config --global core.excludesfile ~/.config/gitignore
# 配置 gitignore 文件
vim ~/.config/gitignore
```

### 5.3. podman
```sh
# 安装 podman
sudo pacman -S podman

# NVIDIA GPU 支持（可选）
sudo pacman -S nvidia-container-toolkit
```

### 5.4. ghostty
```sh
git clone https://github.com/yandy/term-config.git ~/.config/ghostty
sudo pacman -S ghostty
```

### 5.5. neovim

参考 `https://github.com/yandy/neovim-config` [README.md](https://github.com/yandy/neovim-config/blob/main/README.md)

### 5.6. 其他工具
```sh
sudo pacman -S tmux net-tools
```

## 6. 美化

### 6.1. oh-my-posh

[oh-my-posh](https://ohmyposh.dev/) 提供 Git 状态颜色编码和提示的完全自定义命令提示符体验提供主题功能。

![ohmyposh](assets/2026-05-01-23-13-49.png)

```sh
# 安装 oh-my-posh
curl -s https://ohmyposh.dev/install.sh | bash -s

# 安装字体
## cachy os  自带了大量的 nerd 字体，包括 "meslo"，所以大多情况下无需安装字体
# oh-my-posh font install
# This will present a list of Nerd Font libraries, from which you can select Meslo, which includes the Meslo LGM NF font we recommend. Note that you can also install it directly via:
# oh-my-posh font install meslo

# 配置 shell
echo "oh-my-posh init fish --config 'jandedobbeleer' | source" >> ~/.config/fish/config.fish

# 另开一个新终端 或者执行
exec fish
```

## 7. [开发环境配置(合集)](./develop-env-setup.md)

## 8. [常用桌面软件安装与配置](./cachy-os-changyong-ruanjian.md)
