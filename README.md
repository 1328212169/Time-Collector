<div align = "center">

# 拾光者 (Twilight)

基于Astro框架构建的集成CMS的静态博客模板。

[**🖥️ 在线演示**](https://twilight.spr-aachen.com)
[**📝 文档**](https://docs.twilight.spr-aachen.com/en)

[![Bilibili](https://img.shields.io/badge/Bilibili-介绍-blue?logo=Bilibili)](https://space.bilibili.com/359461611/lists/6641229)&nbsp;
[![YouTube](https://img.shields.io/badge/YouTube-介绍-red?logo=YouTube)](https://youtube.com/playlist?list=PLzjq8Hx1SRV7yqZQiACcCJmKPeg5D8JKe&si=Bcz2o0PF8MFvx8ec)

<table style="width: 100%; table-layout: fixed;">
   <tr>
      <td colspan="5"><img alt="桌面版" src="docs/image/Desktop.jpg" style="max-width: 100%;"></td>
   </tr>
   <tr>
      <td><img alt="移动端_4" src="docs/image/Mobile_4.jpg" style="max-width: 100%;"></td>
      <td><img alt="移动端_2" src="docs/image/Mobile_2.jpg" style="max-width: 100%;"></td>
      <td><img alt="移动端_1" src="docs/image/Mobile_1.jpg" style="max-width: 100%;"></td>
      <td><img alt="移动端_3" src="docs/image/Mobile_3.jpg" style="max-width: 100%;"></td>
      <td><img alt="移动端_5" src="docs/image/Mobile_5.jpg" style="max-width: 100%;"></td>
   </tr>
</table>

</div>

---

<div align = "center">

英文 | [**中文**](docs/README_ZH.md)

</div>


## ✨ 特性

### 内容管理
- **CMS功能**: 通过Decap CMS集成实现简易内容管理
- **数据可视化**: 可视化展示个人数据，如项目、技能等
- **自动导航**: 自动生成文章导航

### 组件功能
- **分析支持**: 集成Umami分析，获取访客洞察
- **评论系统**: 基于Twikoo的评论功能
- **音乐播放器**: 支持背景音乐播放和播放列表管理
- **PIO插件**: 交互式live2d角色支持

### 视觉效果
- **流畅过渡动画**: 精美的页面组件过渡动画
- **可定制主题颜色**: 实时可定制的配色方案
- **动态壁纸系统**: 支持轮播和多种显示模式
- **沉浸式粒子效果**: 高度可定制的动画粒子

### 兼容性
- **现代响应式设计**: 完全优化的桌面和移动设备体验
- **多语言支持**: 内置翻译功能，实现全球访问


## 💻 配置

1. **克隆仓库:**
   ```bash
   git clone https://github.com/Spr-Aachen/Twilight.git
   # 进入项目目录
   cd Twilight
   ```

2. **安装依赖:**
   ```bash
   # 如果尚未安装pnpm，请先安装
   npm install -g pnpm
   # 安装项目依赖
   pnpm install
   ```

3. **配置您的博客:**
   - 在 `twilight.config.yaml` 中[自定义博客设置](https://docs.twilight.spr-aachen.com/en/config/core)
   - 在 `.env` 中[支持CMS功能](https://docs.twilight.spr-aachen.com/en/config/cms)
   - 在 `.env` 中[支持Umami分析](https://docs.twilight.spr-aachen.com/en/config/analytics)
   - 在 `src/content` 中[管理网站内容](https://docs.twilight.spr-aachen.com/en/config/content)

4. **启动开发服务器:**
   ```bash
   pnpm dev
   ```


## 🚀 部署

将您的博客部署到任何静态托管平台


## ⚡ 命令

| 命令                        | 操作                          |
|:----------------------------|:------------------------------|
| ~~`pnpm lint`~~             | ~~检查和修复代码问题~~        |
| ~~`pnpm format`~~           | ~~使用Biome格式化代码~~       |
| `pnpm check`                | 运行Astro错误检查            |
| `pnpm dev`                  | 启动本地开发服务器            |
| `pnpm build`                | 构建网站到 `./dist/`          |
| `pnpm preview`              | 本地预览构建结果              |
| `pnpm astro ...`            | 运行Astro CLI命令            |
| `pnpm new-post <filename>`  | 创建新博客文章                |


## 🙏 致谢

- 原型设计   - [Fuwari](https://github.com/saicaca/fuwari)
- 灵感来源   - [Yukina](https://github.com/WhitePaper233/yukina) & [Mizuki](https://github.com/matsuzaka-yuki/Mizuki)
- CMS集成    - [astro-decap-cms-oauth](https://github.com/dorukgezici/astro-decap-cms-oauth)
- 翻译功能    - [translate](https://gitee.com/mail_osc/translate)