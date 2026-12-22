# Bxml928 的博客（Hexo 源码）

- 网站地址：<https://Bxml928.github.io>
- 源码分支：`source`（当前分支）
- 网站静态文件：`main` 分支（由 GitHub Actions 自动生成，请不要手动编辑）

## 在线写文章

1. 打开 `source` 分支的 `source/_posts` 目录：<https://github.com/Bxml928/Bxml928.github.io/tree/source/source/_posts>
2. 点击 **Add file → Create new file**。
3. 文件名用英文或拼音，例如 `xss-learning-notes.md`，不需要加日期前缀。
4. 在文件开头写入下面的 front matter，然后写 Markdown 正文：

```markdown
---
title: XSS 学习笔记
date: 2026-12-22 22:30:00
tags:
  - 网络安全
categories:
  - 学习笔记
---

这里写正文……
```

5. 点击 **Commit changes**，确认提交到 `source` 分支。
6. 等约 1 分钟，GitHub Actions 会自动构建并更新网站。

## 说明

- `date` 请写北京时间，格式为 `YYYY-MM-DD HH:mm:ss`。如果不写，文章日期会变成构建时间，排序可能不对。
- 文件名决定文章链接：`https://Bxml928.github.io/年/月/日/文件名/`；显示标题由 `title` 决定。
- 图片可上传到 `source/images/`，正文里用 `![描述](/images/文件名.png)` 引用。
- 以后不需要再在本地运行 `hexo deploy`。
