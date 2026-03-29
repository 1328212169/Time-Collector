---
title: 模板指南 - 入门指南
published: 2001-10-02
description: "如何使用这个博客模板。"
cover: "./cover.jpg"
coverInContent: false
pinned: true
tags: []
category:
    - 指南:
        - 入门指南
draft: false
---


提示：本指南中未提及的内容，您可以在 [Astro 文档](https://docs.astro.build/) 中找到答案。


## 文章的 Front-matter

```yaml
---
title: 我的第一篇博客文章
published: 2020-02-02
description: 这是我的新 Astro 博客的第一篇文章。
cover: ./cover.jpg
coverInContent: false
tags: []
category: 指南
comment: true
draft: false
---
```


| 属性              | 描述                                                                 |
|------------------|----------------------------------------------------------------------|
| `title`          | 文章标题。                                                              |
| `published`      | 文章发布日期。                                                          |
| `pinned`         | 是否将文章固定在文章列表顶部。                                            |
| `description`    | 文章的简短描述，显示在首页。                                               |
| `cover`          | 文章封面图片路径。<br/>1. 以 `http://` 或 `https://` 开头：网络图片<br/>2. 以 `/` 开头：位于 `public` 目录的图片<br/>3. 无前缀：相对于 Markdown 文件的路径 |
| `coverInContent` | 是否在文章内容中显示封面图片。                                             |
| `tags`           | 文章标签。                                                               |
| `category`       | 文章分类<br/>1. 单分类：`category: 指南`<br/>2. 多分类：`category: [指南, 入门指南]` |
| `licenseName`    | 文章内容的许可证名称。                                                     |
| `author`         | 文章作者。                                                               |
| `sourceLink`     | 文章内容的来源链接或参考。                                                   |
| `comment`        | 是否为此文章启用评论功能，默认为 `true`。                                   |
| `draft`          | 如果文章仍处于草稿状态，则不会显示。                                          |


## 文章文件放置位置

您的文章文件应放置在 `src/content/posts/` 目录中。您也可以创建子目录来更好地组织您的文章和资源。

```
src/content/posts/
├── post-1.md
└── post-2/
    ├── cover.jpg
    └── index.md
```