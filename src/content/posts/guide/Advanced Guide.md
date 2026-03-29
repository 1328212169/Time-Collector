---
title: 模板指南 - 高级定制
published: 2024-02-10
description: "掌握拾光者模板的高级功能和定制选项。"
cover: ""
coverInContent: false
pinned: false
tags: []
category:
    - 指南:
        - 高级定制
draft: false
---


本指南涵盖了拾光者模板中可用的高级定制选项和功能，从全局配置到特殊的 Markdown 扩展。


## 全局配置

`twilight.config.yaml` 文件是您博客配置的核心。以下是一些您可以调整的高级设置：

### 站点与本地化

- **语言与翻译**：使用 `site.translate.enable` 启用客户端翻译。您可以选择不同的服务并配置自动检测。

- **自定义字体**：通过在 `site.font` 下提供 CSS 链接或文件路径添加您自己的字体。

### 视觉效果

- **主题色**：通过调整 `site.themeColor.hue`（0-360）来更改博客的主色调。

- **壁纸模式**：选择 `banner`（横幅）、`fullscreen`（全屏）或 `none`（无）。您还可以为多张壁纸启用 `carousel`（轮播）功能，并带有 `kenBurns` 效果。

- **波浪效果**：使用 `site.wallpaper.banner.waves.enable` 切换横幅上的动画水波纹效果。

- **粒子效果**：使用 `particle.enable` 在背景中启用浮动粒子。

### 用户界面

- **导航栏透明度**：调整 `site.wallpaper.banner.navbar.transparentMode` 在 `semi`（半透明）、`full`（完全透明）或 `semifull`（动态透明）之间切换。

- **侧边栏组件**：在 `sidebar.components` 中重新排序或切换侧边栏组件，如 `profile`（资料）、`announcement`（公告）、`categories`（分类）、`tags`（标签）、`toc`（目录）和 `statistics`（统计）。


## Markdown 扩展

### GitHub 仓库卡片

您可以添加链接到 GitHub 仓库的动态卡片，页面加载时，仓库信息会从 GitHub API 获取。

::github{repo="Spr-Aachen/Twilight"}

使用代码 `::github{repo="Spr-Aachen/Twilight"}` 创建 GitHub 仓库卡片。

```markdown
::github{repo="Spr-Aachen/Twilight"}
```

### 音乐卡片

- 在线音乐
::music{meting="https://api.i-meto.com/meting/api?server=netease&type=song&id=1390882521"}

```markdown
::music{meting="https://api.i-meto.com/meting/api?server=netease&type=song&id=1390882521"}
```

- 本地音乐
::music{title="深海之息" artist="Youzee Music" cover="https://p1.music.126.net/PhKOqFtljgHDDpKYM2ADUA==/109951169858309716.jpg" audio="assets/music/深海之息.m4a" lrc="assets/music/深海之息.lrc"}

```markdown
::music{title="深海之息" artist="Youzee Music" cover="https://p1.music.126.net/PhKOqFtljgHDDpKYM2ADUA==/109951169858309716.jpg" audio="assets/music/深海之息.m4a" lrc="assets/music/深海之息.lrc"}
```

### 提示框

支持以下类型的提示框：`note`（注意）`tip`（提示）`important`（重要）`warning`（警告）`caution`（警告）

:::note
突出显示用户即使在浏览时也应考虑的信息。
:::

:::tip
帮助用户更成功的可选信息。
:::

:::important
用户成功所必需的关键信息。
:::

:::warning
由于潜在风险需要用户立即关注的关键内容。
:::

:::caution
某一操作的潜在负面后果。
:::

- **基本语法**

    ```markdown
    :::note
    突出显示用户即使在浏览时也应考虑的信息。
    :::

    :::tip
    帮助用户更成功的可选信息。
    :::
    ```

- **自定义标题**

    提示框的标题可以自定义。
    :::note[我的自定义标题]
    这是一个带有自定义标题的提示框。
    :::
    ```markdown
    :::note[我的自定义标题]
    这是一个带有自定义标题的提示框。
    :::
    ```

- **GitHub 语法**

    > [!TIP]
    > [GitHub 语法](https://github.com/orgs/community/discussions/16925) 也受支持。
    ```markdown
    > [!TIP]
    > GitHub 语法也受支持。
    ```

- **剧透**

    您可以在文本中添加剧透。文本还支持 **Markdown** 语法。

    内容 :spoiler[被隐藏了 **哇哦**]！
    ```markdown
    内容 :spoiler[被隐藏了 **哇哦**]！
    ```

---

有关更多详细信息，请查看 [文档](https://docs.twilight.spr-aachen.com)。