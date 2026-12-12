---
title: "你好，世界"
date: 2026-12-12T12:00:00+08:00
draft: false
tags: ["Hugo", "博客", "GitHub Pages"]
categories: ["随笔"]
summary: "博客的第一篇文章 —— 记录这个站点是怎么搭起来的。"
---

这是这个博客的第一篇文章。

## 为什么自己搭博客

用现成的平台当然省事，但自己搭一个站点有几个好处：

- 完全掌控内容和样式
- 用 Markdown 写，版本管理
- 部署自动化，推送即上线
- 零成本

## 技术栈

| 组件 | 选择 |
| --- | --- |
| 静态站点生成器 | Hugo Extended |
| 主题 | PaperMod |
| 托管 | GitHub Pages |
| 自动部署 | GitHub Actions |

## 写一篇新文章

```bash
hugo new posts/my-new-post.md
```

然后编辑 `content/posts/my-new-post.md`，把 `draft` 改成 `false`，提交推送即可。

```bash
git add .
git commit -m "post: my new post"
git push
```

GitHub Actions 会自动构建并发布，几十秒后就能在线上看到。

## 小结

折腾的过程本身就是乐趣。接下来会在这里记录更多内容。
