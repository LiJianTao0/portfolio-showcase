<div align="center">

# ✏️ 李建涛 · 作品集展示

**手绘笔记本翻页式的个人作品集展示网站** —— 打开封面，像翻阅一本真实的素描本

[![Live Demo](https://img.shields.io/badge/Live%20Demo-lijiantao0.github.io%2Fportfolio--showcase-ea4aaa?style=flat-square&logo=githubpages&logoColor=white)](https://lijiantao0.github.io/portfolio-showcase/)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-3-88CE02?style=flat-square)
![Vanilla JS](https://img.shields.io/badge/Vanilla%20JS-no%20framework-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Deployed on GitHub Pages](https://img.shields.io/badge/Deployed%20on-GitHub%20Pages-222222?style=flat-square&logo=github&logoColor=white)

[**👉 在线体验**](https://lijiantao0.github.io/portfolio-showcase/)　·　[模板下载（Releases）](../../releases)　·　[使用说明](./使用说明.md)

</div>

---

## 📖 关于这个项目

一本身绘风的**翻页笔记本**：

- 点开封面 → 左页是「关于我」，右页是作品卡片网格
- 顶部**书签**按分类翻页（首页 / 内容1–6），右侧**便签**切到作品展示、内容页
- 点任意卡片 → 翻到**查看器页**，左边是实时预览，右边是「内容1–4」标签页
- 右下角 `✕ Close` 合上笔记本，回到首页

整站纯前端（无后端、无数据库），所有内容写在源码里，改完重新构建即可发布到 GitHub Pages。

## ✨ 特色

- **翻书交互**：GSAP 3D 翻页动画，封面打开 / 合上、书签切换、卡片进入查看器各有节奏
- **内容模板化**：9 张作品卡片都是可替换的内容模板
  - `00–04`：动效类模板（弧形轨道轮播 / 章节堆叠 / 翻页缩放 / 加载动画 ×2）
  - `05–08`：图文段落模板（图左文右 / 图右文左 / 通栏大图 / 居中图文）
- **查看器页**：每个模板都有「内容输入区域」，虚线框标注，方便填内容
- **手绘涂鸦风**：SVG 抖动滤镜、贴纸便签、行楷手写字体
- **全站中文化**：无外部图片依赖（纯色占位图），作者链接已清零

## 🛠 技术栈

| 技术 | 用途 |
|------|------|
| Vite 8 | 构建工具 |
| Vanilla JavaScript | 无前端框架 |
| GSAP + ScrollTrigger | 翻页 / 滚动动画 |
| Lenis | 平滑滚动 |
| GitHub Pages | 静态部署 |

## 🚀 本地运行

```bash
npm install        # 安装依赖
npm run dev        # 开发服务器 → http://localhost:5173
npm run build      # 生产构建 → dist/
npm run pack       # 构建 + 打包部署 zip（portfolio-showcase.zip）
npm run snapshot   # 源码快照（backups/）
```

## 📁 内容怎么改

| 想改什么 | 改哪里 |
|---|---|
| 文字：封面 / 左页 / 书签 / 便签 / 页面标题 / 卡片编号与描述 | `src/data/content.js`（全站文案总配置） |
| 卡片结构：分类、路径 | `src/data/components.js` |
| 每张卡片里面的内容 | `components/<分类>/<卡片>/preview.html` |
| 图片 | `public/works/<卡片编号>/`（规范见 `public/works/README.md`） |
| 配色 / 字体 / 描边 | `src/css/base.css` 的 `:root` 变量 |
| 翻页速度 | `src/js/animations.js`（封面 1.8s / 书签 2.0s / 查看器 2.5s） |

更详细的说明见 [使用说明.md](./使用说明.md)。

## ☁️ 部署（GitHub Pages）

1. 本地改完 → `npm run pack`（或 `npm run build`）
2. 把 `dist/` 里的内容推送到本仓库根目录
3. 仓库 **Settings → Pages** → Source 选择 `main` 分支根目录即可

> `vite.config.js` 已配置 `base: './'`，仓库名或子路径变化都不用改代码。

## 📦 模板

想拿这个网站当模板用？到本仓库 **Releases（发行版）** 下载 `personal-website-template.zip`（无名字的通用版），改个名字、换点内容就能部署成你自己的作品集展示。

## 📄 来源与致谢

本项目复刻自 [ITomPoland/ui-components](https://github.com/ITomPoland/ui-components)（原作者：**Tomasz Szmajda**），在原项目基础上进行了改造（全站中文化、内容模板化、翻页与查看器体验修复、去作者链接等）。

- 上游项目采用 **MIT License**（Copyright © 2026 ITomPoland）
- 本项目**仅作个人学习与非商业使用**，感谢原作者的开源分享

## 🗺 后续计划

- [ ] 替换头像 `avatar.png` 为真实照片
- [ ] 填充 9 张卡片为真实作品内容
- [ ] 自定义「内容1–6」与右侧便签空白页的内容
