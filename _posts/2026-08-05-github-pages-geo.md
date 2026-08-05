---
layout: post
title:  "用GitHub Pages免费搭建AI搜索友好网站的完整方案"
date:   2026-08-05 12:00:00 +0800
categories: [技术]
tags: [GitHub Pages, Jekyll, GEO, 静态网站, 免费托管]
author: 刘泽涛
excerpt: >-
  GitHub Pages 是个人和小团队做 GEO 的完美起点：免费、稳定、天生 SEO 友好。这篇文章把 Jekyll 配置、必备文件、内容策略讲清楚。
---

我做了一个计算：用 GitHub Pages + Jekyll 搭建一个对 AI 搜索友好的技术博客，每个月要花多少钱？

答案是 0 元。

没有服务器月租、没有 CDN 流量费、没有域名续费（除非你想绑定自己的域名）。所有的成本，就是写文章的时间——而这本来就是你愿意投入的成本。

## 为什么 GitHub Pages 特别适合 GEO？

GitHub Pages 有几个特性，恰好命中了 GEO 的核心需求：

**静态文件 = 零后端，爬虫最爱。** 你的整个网站就是一堆 HTML、CSS、JS 文件，没有数据库查询、没有动态渲染。AI 爬虫抓你的页面就像翻一本摊开的书，所见即所得，不存在渲染失败的问题。SPA（单页应用）网站的一大痛点就是 JS 渲染不完整，AI 只能抓到个空壳，GitHub Pages 没有这个烦恼。

**GitHub 的基础设施自带信任分。** GitHub 是全球最大的代码托管平台，AI 搜索引擎对 github.io 域名的信任度天然就高。这跟 SEO 里"域名权威度"的逻辑类似——同一个域名的内容，权威站的就比野鸡站更容易被引用。

**Jekyll 生态自带 GEO 基础设施。** jekyll-seo-tag 插件自动生成 JSON-LD 结构化数据，jekyll-sitemap 自动生成站点地图，jekyll-feed 自动生成 RSS。这三样东西就是 GEO 的"三件套"——你甚至不需要自己手写一行 Schema 代码。

**版本控制 = 内容变化的完整记录。** 每次你修改文章，Git 都会记录。配合 GitHub Actions，可以做到推送代码后自动检查结构化数据的完整性——这个我们后面讲。

## Jekyll 配置清单：三件套配齐

Jekyll 的 GEO 能力主要靠三个插件提供。GEM 文件里加上它们：

```ruby
# Gemfile
source "https://rubygems.org"

gem "jekyll", "~> 4.3"
gem "minima", "~> 2.5"

group :jekyll_plugins do
  gem "jekyll-feed"
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
end
```

然后在 `_config.yml` 里打开这些插件，并填好基础信息：

```yaml
# _config.yml
title: 刘泽涛的博客
tagline: 技术、产品与GEO
description: >-
  一个关于AI搜索优化、前端技术和产品思考的个人博客。
url: "https://liuzetao2017.github.io"
baseurl: ""

author:
  name: 刘泽涛

plugins:
  - jekyll-feed
  - jekyll-seo-tag
  - jekyll-sitemap

# jekyll-seo-tag 需要的社交信息
twitter:
  username: your-twitter
social:
  name: 刘泽涛
  links:
    - https://github.com/liuzetao2017-debug

# jekyll-sitemap 的默认配置
defaults:
  - scope:
      path: ""
    values:
      sitemap: true
```

这里有几个要注意的地方：

- `url` 必须填你的 GitHub Pages 地址（https 开头），jekyll-seo-tag 会用这个 URL 生成 canonical URL 和 JSON-LD 里的 `@id`。
- `description` 会作为页面默认的 meta description，也是 Schema 标记的 `description` 字段。
- `social.links` 里的链接会被标记到 Schema 的 `sameAs` 属性，对 AI 的"身份识别"有帮助。

## 四个必备文件

除了 Jekyll 自动生成的文件，你还需要手动创建或确认这几个文件在仓库根目录里：

### 1. robots.txt

```
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /drafts/

Sitemap: https://liuzetao2017.github.io/sitemap.xml
```

这是最标准的配置：欢迎所有爬虫访问，只拦管理后台和草稿。`Sitemap` 那一行告诉传统搜索引擎和 AI 爬虫，你的站点地图在哪里。

### 2. llms.txt

这是专门给大语言模型看的导航文件。GitHub Pages 不会自动生成它，你需要手动创建：

```markdown
# 刘泽涛的博客 — 技术、产品与GEO

一个关于AI搜索优化（GEO）、前端技术、产品思考的个人技术博客。

## 核心文章
- [GEO实战入门](https://liuzetao2017.github.io/2026/08/05/geo-getting-started/): 从零理解GEO，一个Jekyll博客的完整配置流程
- [Schema.org完全指南](https://liuzetao2017.github.io/2026/08/05/geo-schema-guide/): 7种常用Schema类型的代码示例和踩坑经验
- [GitHub Pages+GEO方案](https://liuzetao2017.github.io/2026/08/05/github-pages-geo/): 免费搭建AI搜索友好网站的完整方案

## 可选信息
- [关于我](https://liuzetao2017.github.io/about/): 了解作者的技术背景
- [文章归档](https://liuzetao2017.github.io/archives/): 查看所有文章
- [GitHub](https://github.com/liuzetao2017-debug): 代码仓库
```

llms.txt 的格式很简单——Markdown 标题 + 带描述的超链接。AI 爬虫不需要解析复杂的 HTML，直接从这里就能获取你网站的全貌。每当你发布新文章，顺手在这个文件里加上一个新链接就行。

### 3. sitemap.xml

jekyll-sitemap 插件会自动生成，放在 `_site/sitemap.xml`。推送代码后 GitHub Pages 构建时会生成。你不需要手动创建，但要确保插件已启用。

验证方式：访问 `https://yourusername.github.io/sitemap.xml`，能看到 XML 格式的页面列表就可以了。

### 4. CNAME（可选）

如果你绑定了自己的域名，在仓库根目录放一个 `CNAME` 文件：

```
yourdomain.com
```

用自己的域名比 github.io 子域名更好——搜索引擎对独立域名的信任度高于子域名，而且万一将来要迁移到其他平台，域名不用变，SEO 和 GEO 积累的引用不会丢失。

## 文章 frontmatter 怎么填才利于 GEO

每篇文章的 frontmatter 是 jekyll-seo-tag 生成 Schema 标记的数据源。填得好，AI 看到的信息就丰富。一个"全副武装"的 frontmatter：

```yaml
---
layout: post
title:  "你的文章标题 — 包含核心关键词"
date:   2026-08-05 12:00:00 +0800
categories: [技术, SEO]
tags: [关键词1, 关键词2, 关键词3]
author: 刘泽涛
excerpt: >-
  一个120-160字的文章摘要，包含核心关键词，不要太长。
image: /assets/images/post-cover.png
---
```

- `title`：标题包含核心关键词，但不要堆砌。比如"GEO入门"比"GEO GEO优化 AI搜索 入门教程"好得多。
- `categories` 和 `tags`：会被生成到 Schema 的 `keywords` 和 `articleSection` 字段里，帮助 AI 理解文章主题。
- `excerpt`：127-160 字的摘要是最理想的长度。太短 AI 得不到足够信息，太长会被截断。
- `author`：jekyll-seo-tag 会自动把这个名字填到 JSON-LD 的 `author.name`。

## 内容策略：怎么写才能被 AI 引用

技术配置做好了，内容质量跟不上也是白搭。GEO 的内容策略和传统 SEO 有重叠，但侧重点不同：

### 长尾关键词比热门关键词更重要

热门关键词（比如"AI"）竞争太激烈，你的新博客很难排到前面。但长尾关键词（比如"Jekyll博客 Schema 配置教程"）搜索量不高，但搜索意图极精准。AI 搜索引擎在处理这类精确问题时，会优先选择内容匹配度最高的页面——而不是流量最大的页面。

### 问题导向的内容天然适合 AI 引用

ChatGPT 和 Perplexity 最常被问的是"怎么做"类型的问题。你的文章如果能直接回答一个具体的问题，被 AI 引用的概率就高得多。

举个例子，与其写"介绍 GEO 的概念"，不如写"怎么让 ChatGPT 搜到你网站的 3 个步骤"。后者就是在回答一个具体问题，AI 引用起来更顺手。

### 结构化 FAQ 一举两得

在文章末尾嵌入几个 FAQ，页面上有真实的问答内容，再配上 FAQPage 的 JSON-LD 标记。AI 在回答问题时就能精准定位到你的 FAQ 部分。

```markdown
## 关于GitHub Pages做GEO的常见问题

**问：GitHub Pages 是免费的吗？**

是的。GitHub Pages 提供免费的静态网站托管，支持 Jekyll，自带 HTTPS 和 CDN。

**问：用自己的域名好还是用 github.io 域名好？**

建议用自己的域名。独立域名在搜索引擎和 AI 搜索引擎中的信任度更高。
```

### 保持更新，别让内容过期

AI 搜索引擎会参考 `dateModified` 字段判断内容的新鲜度。一篇 2024 年的文章和一篇 2026 年 8 月刚更新的同主题文章，AI 更倾向于引用后者。如果你愿意，每隔几个月回头更新一下旧文章的日期和部分内容，是个低成本高回报的维护操作。

## 免费 + GEO 的价值

对于独立开发者、小团队和内容创作者来说，GitHub Pages + Jekyll + GEO 的组合是目前性价比最高的内容分发方案。

你不需要服务器运维技能，不需要每月付账单，不需要跟平台算法较劲——你要做的就是把内容写好，把 Schema 标记配好，把 llms.txt 维护好。剩下的，交给 AI 搜索引擎的爬虫。

SEO 行业已经高度商业化了，关键词竞价、外链建设、内容营销，每一步都要掏钱。但 GEO 不是这样——它更像一种"基础建设"。你把结构化数据建好，后续的边际成本趋近于零。

这也是我选择 GitHub Pages 做技术博客的原因：不是因为我排斥商业方案，而是因为免费方案就够用了。在 GEO 这件事上，认真配置的 GitHub Pages 博客，不一定输给花了几千块买主题和插件的 WordPress 站。

毕竟 AI 爬虫不看你网站好不好看，它只看你的结构化数据有没有写对、内容有没有价值。
