# Eilthorne 的技术博客

个人技术博客，基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod)，
自动部署到 GitHub Pages。

- 站点：https://eilthorne1130-lwh1130.github.io/
- RSS：https://eilthorne1130-lwh1130.github.io/index.xml

## 本地开发

```bash
# 首次克隆（含主题子模块）
git clone --recurse-submodules git@github.com:eilthorne1130-lwh1130/eilthorne1130-lwh1130.github.io.git
cd eilthorne1130-lwh1130.github.io

# 已有仓库没拉子模块
git submodule update --init --recursive

# 本地预览（含草稿）
hugo server -D

# 构建
hugo --gc --minify
```

需要 **Hugo Extended** ≥ 0.158。

## 写文章

```bash
hugo new posts/my-new-post.md
```

编辑 `content/posts/my-new-post.md`，把 front matter 里的 `draft` 改成 `false`，
然后提交推送：

```bash
git add .
git commit -m "post: my new post"
git push
```

GitHub Actions 会自动构建并部署，一两分钟后线上生效。

## 目录结构

```
.
├── hugo.yaml                 # 站点配置
├── content/
│   ├── posts/                # 文章
│   ├── about.md              # 关于页
│   ├── archives.md           # 归档页
│   └── search.md             # 搜索页
├── assets/css/extended/      # 自定义样式（覆盖主题）
├── archetypes/default.md     # 新文章模板
├── themes/PaperMod           # 主题（git submodule）
└── .github/workflows/hugo.yml
```

## 部署

推送到 `main` 触发 `.github/workflows/hugo.yml`：

1. 检出代码（含 submodule）
2. 安装 Hugo Extended
3. `hugo build --gc --minify`
4. 上传产物并用官方 `deploy-pages` 发布

仓库 Settings → Pages → Source 需为 **GitHub Actions**。

## 许可

文章内容版权归作者所有；站点配置与脚本可随意参考。
