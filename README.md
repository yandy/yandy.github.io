# 神奇小龟的个人网站

## 参考资料

- [hexo](https://hexo.io/zh-cn/docs/)


## 常用命令

#### 0. 安装依赖

```sh
pnpm install
```

#### 1. 创建新文章或页面

```sh
pnpm hexo new [layout] <title>
```

`layout` 包含 `post`、`page` 和 `draft`，默认为 `post`

#### 2. 发布草稿(draft)

对于 `draft`，完成编写以后，可以发布为 `post`

```sh
pnpm hexo publish <title>
```

#### 3. 本地预览服务

可以启动一个本地服务器，预览网站效果

```sh
pnpm server
```

#### 4. 构建静态网站

```sh
pnpm build
```

#### 5. 测试

```sh
# 测试特定浏览器（如 Chromium）
pnpm playwright install --with-deps chromium
pnpm test --project=chromium

# 测试所有浏览器
pnpm playwright install --with-deps
pnpm test
```
