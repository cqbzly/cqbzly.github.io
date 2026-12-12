# duanyu 的笔记

## 在 VS Code 写文章

打开整个博客目录，在 `_posts/` 新建 Markdown 文件，文件名用 `YYYY-MM-DD-英文短标题.md`。例如 `2026-12-12-reading-notes.md`。

```markdown
---
layout: post
title: "一篇论文的阅读笔记"
description: "填写首页要显示的一句话摘要。"
categories: research
---

从这里写正文。可以插入图片、代码块和链接。
```

科研笔记用 `categories: research`，随笔用 `categories: essays`。图片可以放到 `assets/`，在正文里用 `![说明](/assets/图片文件名.jpg)` 引用。

在 VS Code 按 `⇧⌘V` 可以预览 Markdown。安装兼容的 Ruby 和 Bundler 后，可用以下命令在本地预览整站。

```sh
bundle install
bundle exec jekyll serve
```

打开 http://localhost:4000。稿件可以先放在本地的 `_drafts/`，要发布时再移到 `_posts/`，加上带日期的文件名。`_drafts/` 已被 Git 忽略。

## 发布

在 VS Code 的「源代码管理」中提交并同步到 GitHub 的 `main` 分支。仓库的 Settings → Pages 使用 Deploy from a branch，分支选 `main`，目录选 `/ (root)`。配置一次后，GitHub Pages 会在每次推送后构建博客。
