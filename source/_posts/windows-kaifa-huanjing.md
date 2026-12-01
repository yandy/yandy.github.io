---
title: Windows 开发环境
toc: true
date: 2024-10-06 19:05:50
categories: ['最佳实践']
tags:
  - windows
---


## 1. 基础工具

### 1.1. Shell

在应用商店安装 [`Windows Terminal`](https://apps.microsoft.com/detail/9N0DX20HK701?hl=zh-cn&gl=CN&ocid=pdpshare) 和 [`PowerShell`](https://apps.microsoft.com/detail/9MZ1SNWT0N5D?hl=zh-hans&gl=CN&ocid=pdpshare)

#### 配置 `Powershell`

```pwsh
# 创建 profile
New-Item -Path $PROFILE -Type File -Force

# 配置执行策略, 参考 https:/go.microsoft.com/fwlink/?LinkID=135170
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

<!-- more -->

#### 配置 `Windows Terminal的`

见[美化 Windows Terminal](./windows-terminal-meihua.md)

### 1.2. 网络工具

[Clash Verge](https://clashverge.net/)

### 1.3. Vscodium

安装

```pwsh
winget install --id VSCodium.VSCodium -e --source winget
```

### 1.4. Git

安装和配置:

```pwsh
# 安装
winget install --id Git.Git -e --source winget

# 配置
git config --global user.name "Michael Ding"
git config --global user.email "yandy.ding@gmail.com"
git config --global core.symlinks true

winget install --id GitHub.cli -e --source winget
gh auth login
```

自动补全：

```pwsh
# 安装
Install-Module -Name posh-git -Repository PSGallery -Scope CurrentUser

# 配置 $PROFILE
Add-Content -Path $PROFILE -Value @'
# posh-git
Import-Module -Name posh-git
'@
```

### 1.6. 7-zip

安装 [7-zip](https://sparanoid.com/lab/7z/)

```pwsh
winget install --id 7zip.7zip -e --source winget
```

### 1.7. WSL(Windows Subsystem for Linux) [可选]

[安装 WSL](./wsl-kaifa-huanjing.md)

## 2. Language

- [C++](./cpp-kaifa-huanjing.md)
- [Rust](./rust-kaifa-huanjing.md)
- [Javascript](./javascript-kaifa-huanjing.md)
- [Python](./python-kaifa-huanjing.md)
