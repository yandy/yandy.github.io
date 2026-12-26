---
title: 在 Linux 上从源码运行 Open Design
toc: true
date: 2026-12-26 22:30:00
categories: ['最佳实践']
tags:
  - linux
  - design
  - cachyos
  - ai
---

[open-design](https://github.com/nexu-io/open-design)（OpenDesign）是一个「协作式 AI 设计 Agent 工作台」：从一句需求出发，让你已经装好的编码 Agent CLI（Claude Code、Codex、Pi、OpenCode 等）按选定的设计系统（仓库自带 151 个 `DESIGN.md` 品牌包）和设计模板（原型、Deck、图片、视频、音频）生成产物，并实时流式预览。桌面端是 Electron 壳，背后是 daemon + Next.js web 两个 sidecar，由仓库自带的 `tools-dev` 统一拉起。

官方给 Linux 的安装包只有可选通道的 AppImage，想用最新的开发版或者本地改代码，最省事的方式还是从源码跑 dev 版。下面是我在自己机器（CachyOS、x86_64、Wayland）上跑通并挂进开始菜单的完整步骤。

几个先要知道的事实，能帮你判断值不值得动手：

- 仓库装完依赖约 **3.9 GB**（其中 `node_modules` 占 2.5 GB），留出 5 GB 磁盘；
- Node 必须 **24.x**：`tools-dev` 会检查主版本号，Node 26 直接报错；
- pnpm 用仓库 `packageManager` 锁定的 **10.33.2**，pnpm 会自动切到该版本；
- `pnpm tools-dev` 一条命令会同时拉起 daemon + web + desktop 三个进程并转入后台，不需要终端常驻。

<!-- more -->

## 1. 准备 git repo

### 初次下载

```sh
cd "$HOME/.local/src"   # <-- 改成你的存放源码的路径
git clone --depth 1 --revision 'open-design-v0.27.4' https://github.com/nexu-io/open-design.git open-design
cd open-design
```

### 后续更新

```sh
cd "/path/to/open-design"   # <-- 改成你的存放源码的路径
git fetch --depth 1 origin tag '<new tag>' && git switch --detach '<new tag>'
git fetch --depth 1 origin '<new branch>' && git switch --detach '<new branch>'
```

## 2. 构建环境

### 安装依赖

```sh
pnpm install
```

`postinstall` 脚本（`scripts/postinstall.mjs`）会自动编译 workspace 里的内部包，并构建 `apps/daemon`、`apps/desktop`、`tools/dev` 等目标，这一步最耗时。原生模块（better-sqlite3、electron、sharp）也在这一步编译，所以机器上需要有 `python3`、`make` 和 C/C++ 编译器。

## 3. 开始菜单启动项

图标直接用仓库里打包脚本的那张图（`tools/pack/resources/linux/icon.png`，1024×1024），按官方打包的 XDG 路径约定装到 `hicolor/512x512/apps/` 下：

```sh
install -Dm644 /path/to/open-design/tools/pack/resources/linux/icon.png \
  ~/.local/share/icons/hicolor/512x512/apps/open-design-default.png
```

写菜单项 `~/.local/share/applications/open-design-default.desktop`：

```ini
[Desktop Entry]
Categories=Development;Utility;
Comment=Open Design dev mode
Exec=pnpm tools-dev
GenericName=Open Design
Icon=open-design-default
MimeType=x-scheme-handler/od;
Name=Open Design
NoDisplay=false
Path=/path/to/open-design
PrefersNonDefaultGPU=false
StartupNotify=true
StartupWMClass=Open Design
Terminal=false
TerminalOptions=
Type=Application
X-KDE-SubstituteUID=false
X-KDE-Username=
```

文件名和 `Icon=` 都叫 `open-design-default`，是照着仓库 `tools/pack/resources/linux/open-design.desktop.template` 的字段抄的：官方打包版装出来就是 `open-design-<namespace>.desktop` + `open-design-<namespace>.png`，这样窗口的 `StartupWMClass=Open Design` 能正确归到同一个任务栏图标上。

验证：

```sh
desktop-file-validate ~/.local/share/applications/open-design-default.desktop
kbuildsycoca6 --noincremental                # Plasma 重建菜单索引
update-desktop-database ~/.local/share/applications
xdg-mime query default x-scheme-handler/od   # 应输出 open-design-default.desktop
```

之后在开始菜单里搜 `Open Design` 就能点开。

几个容易踩的点：

- `Exec=pnpm tools-dev` 依赖 GUI 进程的 `PATH` 里能找到 `pnpm`（用户目录下的安装位置，比如 `~/.local/share/pnpm/bin`，常常不在菜单进程的 `PATH` 里）。如果菜单点开没反应，先在终端里跑一次 `pnpm tools-dev` 确认能起来，再把 `Exec=` 改成 pnpm 的绝对路径；
- `Path=` 必须写仓库的绝对路径，`tools-dev` 要在仓库根目录找 workspace；
- `Terminal=false` ：`tools-dev` 把 daemon/web/desktop 放后台后自己就退出了，日志写在仓库 `.tmp/tools-dev/default/logs/` 下，不需要终端；
- `desktop-file-validate` 会给出两条提示：`Categories=Development;Utility;` 有两个 main category（菜单里可能重复出现，想干净就删掉 `Utility;`），`TerminalOptions=` 已废弃（空值可以直接删）；
- `MimeType=x-scheme-handler/od;` 用来接住 `od://` 深链（插件市场、原型预览里会用到），配合 `update-desktop-database` 才会写进 `mimeinfo.cache`。

## 4. 启动与日常命令

从开始菜单点开，或者手动：

```sh
cd /path/to/open-design
pnpm tools-dev          # 后台启动 daemon + web + desktop
pnpm tools-dev status   # 查看三个进程状态和端口
pnpm tools-dev logs     # 查看日志
pnpm tools-dev restart  # 重启（可加 --daemon-port / --web-port 换端口）
pnpm tools-dev stop     # 全部停掉
```

首次打开时应用会扫描 `PATH` 上的编码 Agent CLI 并选中一个（例如识别到 `pi`），也可以在 Settings 里配 BYOK 模型。项目数据落在仓库根目录的 `.od/`（`app.sqlite`、`projects/`、`artifacts/` 等），这个目录已经在 `.gitignore` 里，不会进 git。

## 5. od 命令行

除了桌面和网页，仓库还带一个命令行入口 `od`（`apps/daemon/bin/od.mjs`，实际逻辑在 `pnpm install` 的 postinstall 构建出来的 `apps/daemon/dist/cli.js` 里）。不带子命令时它启动本地 daemon 并打开 web UI；`media`、`plugin`、`mcp`、`export`、`lint`、`agent` 等子命令则是薄客户端，通过 HTTP 打到正在运行的 daemon。如果提示找不到 `dist/cli.js`，先补构建一次：

```sh
pnpm --filter @open-design/daemon build
```

把仓库包一层脚本放到 `~/.local/bin/od`：

```sh
#!/bin/bash -e

root="/path/to/open-design"

exec node "$root/apps/daemon/bin/od.mjs" "$@"
```

```sh
chmod +x ~/.local/bin/od
od version
```

常用子命令：

```sh
od --help                               # 顶层用法
od                                      # 起本地 daemon 并打开 web UI（默认 7456 端口）
od status                               # 查看 daemon 状态
od mcp install <agent>                  # 把 MCP 服务器装进编码 Agent（claude/codex/pi/...）
od plugin list                          # 列出已安装插件
od agent setup deepseek-harness         # 安装/修复 DeepSeek Harness 连接组件
od export <file> --project <id> --format pdf --out <path>
od lint <file.html> --fail-on p1        # 产物 lint
```

脚本里的 `node` 同样来自 `PATH`，所以和桌面启动项一样，运行环境要能找到 Node 24。

## 附：官方打包通道

如果不想碰源码，仓库也自带打包脚本 `tools-pack`：

```sh
pnpm tools-pack linux build --to appimage
pnpm tools-pack linux install
```

它会生成 `~/.local/bin/Open-Design.default.AppImage`、菜单项和图标，并按 namespace 隔离数据目录，可以多套并存。只是 Linux 这条线不在主 CI 门禁里，属于可选通道；在滚动发行版（Arch/CachyOS）上原生构建的 AppImage 会链接较新的 glibc，要兼容老发行版需加 `--containerized`（依赖 Docker）。
