---
layout: post
title:  "我是怎么让ChatGPT搜到我家网站的——GEO实战入门"
date:   2026-08-05 12:00:00 +0800
categories: [技术, SEO]
tags: [GEO, AI搜索, SEO, GitHub Pages, Jekyll]
author: 刘泽涛
excerpt: >-
  从零开始理解GEO（生成式引擎优化），搞清楚它和传统SEO的区别，再用一个Jekyll博客实战演示怎么让AI搜索引擎引用你的内容。
---

一周前，我突发奇想用 ChatGPT 搜了一下自己博客的文章，结果——啥也没搜到。

说实话，那一瞬间挺扎心的。明明文章都发布在 GitHub Pages 上，Google 也能搜到，但 ChatGPT Search 就是不理我。这说明一个问题：**能被传统搜索引擎搜到，不等于能被 AI 搜到。**

这就是 GEO 要解决的问题。

## 什么是 GEO？

GEO，全称 Generative Engine Optimization（生成式引擎优化），说白了就是让你的内容能被 ChatGPT、Perplexity、Google AI Overviews 这类 AI 搜索工具引用和推荐。

SEO 的核心逻辑是"让搜索引擎爬虫读懂你的页面"，而 GEO 多了两层：**让 AI 模型能理解你的内容**、**让 AI 模型愿意引用你的内容**。

两者的差别用一个表格说清楚：

| 维度 | SEO | GEO |
|------|-----|-----|
| 目标对象 | Google/Bing 爬虫 | AI 大语言模型 |
| 核心手段 | 关键词密度、外链、meta标签 | 结构化数据、语义化内容、权威性建设 |
| 衡量标准 | 搜索结果排名 | 是否被AI引用、引用准确性 |
| 技术门槛 | 中等 | 中等偏低（概念新，但手段简单） |
| 红利窗口 | 进入存量博弈 | 还在早期，机会大 |

简单来说：SEO 打的是"关键词排名"这张牌，GEO 打的是"内容引用"这张牌。

## AI 搜索引擎到底是怎么找到内容的？

先搞清楚几个主流 AI 搜索引擎的工作方式，才知道该朝哪个方向努力。

**ChatGPT Search** 的核心机制是：当你提问时，它会判断这个问题"需要实时信息"，然后调用 Bing 的搜索 API 获取网页结果，再把网页内容喂给模型做总结和引用。也就是说，ChatGPT Search 本质上是**Bing 搜索结果 + GPT 模型加工**。如果你在 Bing 上都排不到前几页，ChatGPT 大概率也不会引用你。

**Perplexity** 比较激进，它独立构建了自己的搜索索引，不完全依赖 Google 或 Bing。Perplexity 更看重页面本身的信息密度和结构化程度，对 Schema 标记尤其敏感。

**Google AI Overviews** 是 Google 自家搜索引擎的延伸，它直接从 Google 索引中提取内容生成摘要。这意味着，你在 Google 上的排名依然是 AI Overviews 的基础，但 Google 会额外评估内容的"可信度"和"直接回答能力"。

不管哪家 AI 搜索引擎，它们判断一个网页值不值得引用的共同逻辑是：

1. **结构化数据标记** — 你能不能告诉 AI "我是一篇文章的作者，发布于某天，主要内容是…"
2. **内容质量与权威性** — 你是不是在认真写东西，还是拼凑的垃圾内容
3. **语义化 HTML** — 你的页面结构是否清晰，AI 能不能准确提取正文
4. **机器人可访问性** — 你有没有通过 robots.txt 和 llms.txt 告诉爬虫怎么抓你

## 让 AI 搜到你的四个核心操作

### 1. Schema.org 结构化数据（JSON-LD）

这是 GEO 的"王牌武器"。Schema.org 是一套语义标记标准，你用 JSON-LD 格式在 HTML 里嵌入一小段 JSON，告诉 AI 你的页面是什么。

一个博客文章的 JSON-LD 长这样：

```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "我是怎么让ChatGPT搜到我家网站的",
  "author": {
    "@type": "Person",
    "name": "刘泽涛"
  },
  "datePublished": "2026-08-05",
  "dateModified": "2026-08-05",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://liuzetao2017.github.io/2026/08/05/geo-getting-started/"
  },
  "description": "从零理解GEO，教你让AI搜索引擎引用你的博客内容。"
}
```

这段 JSON 放到 HTML 的 `<head>` 或 `<body>` 里（Jekyll 的 jekyll-seo-tag 插件可以自动生成），AI 爬虫一抓就知道：这是一篇博客文章，作者是刘泽涛，发布于 8 月 5 号，讲的是 GEO 入门。

### 2. llms.txt 文件

这是 2025 年兴起的新标准——专门给大语言模型看的"导航地图"。在网站根目录放一个 `/llms.txt` 文件，用 Markdown 格式列出你的核心页面，AI 抓取时会优先从这里了解你的内容结构。

```
# My Blog
一个关于技术和GEO的个人博客。

## 核心内容
- [GEO实战入门](https://example.com/geo-getting-started/): AI搜索优化的入门指南
- [Schema.org完全指南](https://example.com/schema-guide/): 结构化数据上手指南

## 更多资源
- [关于我](https://example.com/about/)
- [所有文章](https://example.com/archives/)
```

这个文件相当于给 AI 爬虫递了一张名片：我是谁，我有什么好东西，都列在这儿了。

### 3. 语义化 HTML

HTML5 里那些 `article`、`section`、`nav`、`main` 标签不是摆设。AI 爬虫识别正文内容时，首先看 `article` 和 `main` 标签里有什么。用 `div` 堆出来的页面，AI 得自己猜哪部分是正文，猜错的概率不小。

Jekyll 默认的 Minima 主题就做得不错——文章内容放在 `article` 标签里，导航和侧边栏各得其位。用静态网站生成器的一个好处就是，这些语义标签默认就是对的。

### 4. robots.txt 配置

robots.txt 本来是控制传统搜索引擎爬虫的，但现在 AI 爬虫也会遵循它。如果你的 robots.txt 太严格，把关键页面屏蔽了，AI 想引用你也引用不了。

一个标准、宽松的配置：

```
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /drafts/

Sitemap: https://yourdomain.com/sitemap.xml
```

这里的关键是 `Allow: /` —— 你欢迎所有爬虫来抓你的内容。除了管理后台和草稿，没什么好藏的。

## 实操：一个 Jekyll 博客的完整 GEO 配置

拿我这个博客来说，GEO 配置其实不算复杂，一共就改了几个地方。

**第一步：启用 Jekyll SEO Tag 插件。**

在 `Gemfile` 里加上：

```ruby
gem 'jekyll-seo-tag'
```

在 `_config.yml` 里引入插件并配置基本信息：

```yaml
plugins:
  - jekyll-seo-tag
  - jekyll-sitemap
  - jekyll-feed

title: 刘泽涛的博客
tagline: 技术、产品与GEO
description: >-
  一个关于AI搜索优化、前端技术和产品思考的个人博客。
url: "https://liuzetao2017.github.io"
author:
  name: 刘泽涛
  email: your-email@example.com

twitter:
  username: your-twitter
social:
  name: 刘泽涛
  links:
    - https://github.com/liuzetao2017-debug
```

jekyll-seo-tag 会自动给每个页面生成 Open Graph 标签、Twitter Card 标签、JSON-LD 结构化数据，不用手写。

**第二步：在每篇文章的 frontmatter 里写好元数据。**

```yaml
---
layout: post
title:  "我是怎么让ChatGPT搜到我家网站的——GEO实战入门"
date:   2026-08-05 12:00:00 +0800
categories: [技术, SEO]
tags: [GEO, AI搜索, SEO, GitHub Pages, Jekyll]
author: 刘泽涛
---
```

author 字段会被 jekyll-seo-tag 自动填充到 JSON-LD 的 `author.name` 里。日期、分类、标签也都会被标记。

**第三步：创建 llms.txt 和确保 robots.txt 正确。**

在仓库根目录加上 `llms.txt` 和 `robots.txt`。GitHub Pages 会自动生成 `sitemap.xml`。

做完这三步，推送到 GitHub，等几分钟让 GitHub Pages 重新构建，你的 GEO 基础设施就算搭好了。

## 怎么验证自己的网站有没有被 AI 引用？

最直接的办法：**去 ChatGPT 里搜。**

打开 ChatGPT，开启联网搜索模式，输入一些跟你文章主题相关的长尾问题。比如我写了一篇关于 GEO 的文章，我就问："怎么让 ChatGPT 搜到我的博客文章？"

如果 ChatGPT 引用了你的文章链接，说明成功了。搜不到也别灰心，GEO 不是一次配置就立竿见影的事——AI 搜索引擎的索引更新有自己的节奏。

第二个办法是用 Perplexity。Perplexity 更激进地抓取新内容，如果你的网站配置正确，一般几天内就能看到引用。在 Perplexity 的搜索框里用 `site:yourdomain.com` 操作符，查看有没有你的内容。

第三个是 Google Search Console。虽然这是传统 SEO 工具，但它能告诉你 Google 有没有索引你的页面。Google 索引了，AI Overviews 才有可能引用。

另外，Schema.org 官方提供了 [Schema Markup Validator](https://validator.schema.org/) 工具，粘贴你的网页 URL 就能验证结构化数据是否被正确解析。用 jekyll-seo-tag 生成的结构化数据一般不会出错，但自己手写的 JSON-LD 建议跑一遍验证。

GEO 现在还处于很早期的阶段。玩的人不多，搜索引擎公司的官方指导文档也还在完善。但正因为如此，值得投入。早一步把结构化数据配好、把 llms.txt 放上、把内容质量做扎实——等 AI 搜索成为主流的搜索方式时，你的内容就比别人多了一个先发优势。

这不是 SEO 的替代品，而是它的自然延伸。未来的搜索，是关键词匹配 + 语义理解 + AI 引用的三重组合。GEO 补上了最后一块拼图。
