# 刘泽涛的博客

基于 GitHub Pages + Jekyll 的个人技术博客。为 AI 搜索引擎优化，支持结构化数据和 RSS 订阅。

## 本地预览（可选）

```bash
# 安装 Ruby 和 Bundler
gem install bundler

# 安装依赖
bundle install

# 启动本地服务器
bundle exec jekyll serve

# 浏览器打开 http://localhost:4000
```

## 如何发布

1. **将此文件夹全部推送到 GitHub 仓库 `liuzetao2017-debug.github.io`**
2. GitHub 会自动构建并部署
3. 几分钟后访问：**https://liuzetao2017-debug.github.io**

## 如何写新文章

在 `_posts/` 目录下创建新的 Markdown 文件，命名格式：

```
YYYY-MM-DD-文章标题.md
```

文章头部的 YAML 格式：

```yaml
---
layout: post
title:  "文章标题"
date:   2026-08-05 12:00:00 +0800
categories: [技术]
tags: [标签1, 标签2]
author: 刘泽涛
---
```

## AI 优化特性

- ✅ JSON-LD 结构化数据（Schema.org BlogPosting）
- ✅ Open Graph 标签
- ✅ 自动 sitemap.xml 生成
- ✅ RSS/Atom Feed
- ✅ robots.txt（允许所有 AI 爬虫）
- ✅ 语义化 HTML

## 技术栈

- GitHub Pages（免费托管）
- Jekyll（静态网站生成器）
- minima 主题
- jekyll-seo-tag / jekyll-sitemap / jekyll-feed 插件
