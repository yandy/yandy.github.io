---
title: Javascript 开发环境
toc: true
date: 2024-11-06 15:38:24
categories: ['最佳实践']
tags:
  - javascript
---

## 1. Overview

| Windows | Linux/WSL |
| --- | --- |
| ✓ | ✓ |

## 2. Windows

### 2.1 pnpm

#### 安装

```pwsh
irm https://get.pnpm.io/ps1 | iex
```

#### 配置

```pwsh
pnpm config set registry https://registry.npmmirror.com/
pnpm config set --json tools '{\"node\":{\"channels\":{\"release\":\"https://npmmirror.com/mirrors/node/\"}}}'
```

<!-- more -->

### 2.2 node/npm

```pwsh
pnpm runtime set node lts -g
pnpm add -g npm
npm config set registry https://registry.npmmirror.com
```

### 2.3 electron

```pwsh
# 更新 $PROFILE
Add-Content -Path $PROFILE -Value @'
# electron
$env:ELECTRON_MIRROR = "https://npmmirror.com/mirrors/electron/"

'@
```

## 3. Linux/WSL

### 3.1 pnpm

#### 安装

```sh
curl -fsSL https://get.pnpm.io | sh -
```

#### 配置

```sh
pnpm config set registry https://registry.npmmirror.com/
pnpm config set --json tools '{"node":{"channels":{"release":"https://npmmirror.com/mirrors/node/"}}}'
```

### 3.2 node/npm

```sh
pnpm runtime set node lts -g
pnpm add -g npm
npm config set registry https://registry.npmmirror.com
```

### 3.3 electron

`$HOME/.bashrc`

```bash
export ELECTRON_MIRROR="https://npmmirror.com/mirrors/electron/"
```

`$HOME/.config/fish/conf.d/electron.fish`

```fish
set -x ELECTRON_MIRROR "https://npmmirror.com/mirrors/electron/"
```
