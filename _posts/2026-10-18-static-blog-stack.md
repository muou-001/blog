---
layout: post
title: 这个博客的技术栈，只有 Markdown 和 CSS
date: 2026-10-18
excerpt: 没有 React、没有 npm、没有本地构建，也能有一个能持续写作的博客。
tags:
  - Jekyll
  - 工具
---

把博客真正跑起来，只用到三样东西：Markdown 文件、一份样式表，和 GitHub Actions。

## 目录里有什么

```text
_config.yml         站点标题、语言、永久链接
index.html          首页（Jekyll 模板语法）
about.md            关于页
_layouts/           页面骨架
_posts/             Markdown 文章
assets/style.css    全部样式
.github/workflows/  自动构建与发布
```

## 一次推送发生了什么

1. 我把改动 push 到 `main` 分支。
2. GitHub Actions 读取 `.github/workflows/pages.yml`。
3. `actions/jekyll-build-pages` 把 Markdown 编译成 HTML，放进 `_site`。
4. `actions/deploy-pages` 把 `_site` 发布到 GitHub Pages。

整个过程在我的电脑上不需要安装任何构建工具，本地只要能 `git push` 就够了。

## 为什么不用前端框架

这个博客只有文字和版式。框架会带来构建步骤、依赖更新和安全补丁，而我想要的是打开编辑器就能写。

> 工具越少，越容易坚持写下去。

样式和结构分开以后，改配色只要动 `assets/style.css` 顶部的几个变量，改内容只动 `_posts` 里的文件，两者互不打扰。
