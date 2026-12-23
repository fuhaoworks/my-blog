# 我的个人博客

基于 [Hugo](https://gohugo.io/) 构建，通过 GitHub Actions 自动编译并托管于 GitHub Pages，使用阿里云云解析 DNS 绑定自定义域名。

- **在线地址**：<https://blog.fuhao.tech>
- **托管平台**：GitHub Pages（GitHub Actions 部署）
- **DNS 解析**：阿里云云解析 DNS

## 目录结构

```text
.
├── .github/workflows/hugo.yml   # GitHub Actions 自动构建与部署脚本
├── archetypes/                  # 新建文章的 front matter 模板
├── assets/                      # 需要 Hugo Pipes 处理的资源（SCSS/JS/图片等）
├── content/
│   └── posts/                   # 博文目录（推荐使用 Page Bundle 管理配图）
├── static/
│   └── CNAME                    # 固化自定义域名，避免构建覆盖
├── themes/                      # 博客主题（Git Submodule）
└── hugo.toml                    # Hugo 主配置文件
```

## 本地调试

``` sh

# 1. 克隆仓库（含主题子模块）
git clone --recursive git@github.com:fuhaoworks/my-blog.git
cd my-blog

# 2. 本地启动实时预览（包含草稿）
hugo server -D

# 3. 新建一篇文章（Page Bundle 形式，方便同级存放配图）
hugo new content posts/新内容.md

# 4. 本地生产构建测试
hugo --gc --minify

```

## 许可
- 原创文章内容：保留所有权利，转载请注明出处。
