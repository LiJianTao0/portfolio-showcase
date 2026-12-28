<div align="center">

# ✏️ 李建涛 · 作品集展示

**手绘笔记本翻页式的个人作品集展示网站** —— 打开封面，像翻阅一本真实的素描本

[![Live Demo](https://img.shields.io/badge/Live%20Demo-lijiantao0.github.io%2Fportfolio--showcase-ea4aaa?style=flat-square&logo=githubpages&logoColor=white)](https://lijiantao0.github.io/portfolio-showcase/)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-3-88CE02?style=flat-square)
![Vanilla JS](https://img.shields.io/badge/Vanilla%20JS-no%20framework-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Deployed on GitHub Pages](https://img.shields.io/badge/Deployed%20on-GitHub%20Pages-222222?style=flat-square&logo=github&logoColor=white)
![License](https://img.shields.io/badge/upstream-MIT-blue?style=flat-square)

[**👉 在线体验**](https://lijiantao0.github.io/portfolio-showcase/)　·　[**📦 模板下载**](https://github.com/LiJianTao0/portfolio-showcase/releases/latest)　·　[**📁 查看源码**](#-项目结构)

</div>

---

## 📑 目录

- [关于这个项目](#-关于这个项目)
- [特色亮点](#-特色亮点)
- [技术栈](#-技术栈)
- [项目结构](#-项目结构)
- [本地运行](#-本地运行)
- [内容修改指南](#-内容修改指南)
  - [全站文案总配置](#1-全站文案总配置)
  - [顶部书签](#2-顶部书签)
  - [右侧便签](#3-右侧便签)
  - [卡片清单与 9 张卡片位置](#4-卡片清单与-9-张卡片位置)
  - [卡片内部内容](#5-卡片内部内容)
  - [添加一张新卡片](#6-添加一张新卡片)
- [界面与样式](#-界面与样式)
- [换头像与换图片](#-换头像与换图片)
- [构建与部署](#-构建与部署)
- [交给 AI 改的提示词模板](#-交给-ai-改的提示词模板)
- [注意事项（踩过的坑）](#-注意事项踩过的坑)
- [常见问题 FAQ](#-常见问题-faq)
- [模板下载](#-模板下载)
- [来源与致谢](#-来源与致谢)
- [后续计划](#-后续计划)

---

## 📖 关于这个项目

一本手绘风的**翻页笔记本**：

| 步骤 | 交互 |
|---|---|
| ① | 点开封面 → 左页是「关于我」，右页是作品卡片网格 |
| ② | 顶部**书签**按分类翻页（首页 / 内容1–6），右侧**便签**切到作品展示或内容页 |
| ③ | 点任意卡片 → 翻到**查看器页**，左边是实时预览，右边是「内容1–4」标签页 |
| ④ | 右下角 `✕ Close` 合上笔记本，回到封面 |
| ⑤ | 左下角 `? 使用说明` 弹出速查卡，一键跳到本自述文件的使用指南 |

整站**纯前端**（无后端、无数据库、无需登录），所有内容写在源码里，改完重新构建并发布到 GitHub Pages 即生效。

> **一句话理解**：本地改源码 → `npm run build` 生成 `dist/` → 把 `dist/` 推送到 GitHub → 网站更新。

## ✨ 特色亮点

- **翻书交互**：GSAP 3D 翻页动画，封面打开 / 合上、书签切换、卡片进入查看器各有节奏（1.8s / 2.0s / 2.5s）
- **内容模板化**：9 张作品卡片都是可替换的内容模板
  - `00–04`：动效类模板（弧形轨道轮播 / 章节堆叠 / 翻页缩放 / 加载动画 ×2）
  - `05–08`：图文段落模板（图左文右 / 图右文左 / 通栏大图 / 居中图文）
- **查看器页**：每个模板都有「内容输入区域」，虚线框标注，方便填入自己的内容
- **手绘涂鸦风**：SVG 抖动滤镜、贴纸便签、行楷手写字体、纸张纹理底纹
- **全站中文化**：无外部图片依赖（占位图为纯色 SVG），原作者外链已清零
- **易维护**：全站文案集中在 `src/data/content.js`，一条命令 `npm run pack` 完成构建 + 打包

## 🛠 技术栈

| 技术 | 用途 |
|------|------|
| [Vite 8](https://vite.dev/) | 构建工具（自动扫描 `components/` 下所有 html） |
| Vanilla JavaScript | 无前端框架，原生 ES Module |
| [GSAP 3](https://gsap.com/) + ScrollTrigger | 翻页 / 滚动动画 |
| [Lenis](https://lenis.darkroom.engineering/) | 平滑滚动 |
| GitHub Pages | 静态托管 |

## 📁 项目结构

> 本仓库只存放**构建产物**（`index.html`、`assets/`、`components/` 等）；下表是源码仓库 `ui-components/` 的结构。

| 路径 | 是什么 | 什么时候会用到 |
|---|---|---|
| `index.html` | 整本书的骨架：封面、左页关于我、右页卡片网格、书签、便签、关闭按钮 | 一般只改结构，**文字去 `content.js` 改** |
| `src/data/content.js` | **全站文案总配置**：封面、欢迎语、书签、便签、页面标题、卡片编号与描述 | ⭐ **改文字首选这里** |
| `src/data/components.js` | 卡片结构清单（`id` / `tags` 分类 / `path` 路径） | 加卡片、改分类 |
| `src/js/applyContent.js` | 启动时把 `content.js` 文案写进页面 | 一般不用动 |
| `src/js/grid.js` | 卡片渲染、书签过滤、便签跳转 | 一般不用动 |
| `src/js/animations.js` | 翻页动画、书签动画、合书 | ⭐ 改翻页速度、动画效果 |
| `src/js/main.js` | 入口：初始化、按钮绑定 | 绑定新按钮 |
| `src/css/base.css` | 全站颜色、字体、纸张纹理变量 | ⭐ 改配色、字体 |
| `src/css/book.css` | 书本、封面、翻页样式 | 改封面标题字号/倾斜 |
| `src/css/grid.css` | 卡片网格样式 | 改卡片大小/间距 |
| `src/css/sidebar.css` | 顶部书签、右侧便签样式 | 改书签/便签外观 |
| `src/css/help.css` | 左下角「使用说明」按钮与说明卡样式 | 改说明卡外观 |
| `src/css/viewer.css`、`viewer-overrides.css` | 查看器（卡片内页）样式 | 改查看器外观 |
| `src/css/mobile.css` | 手机端适配 | 改移动端表现 |
| `components/` | 9 张卡片各自的页面（`index.html` 外壳 + `preview.html` 预览 + `src/` 样式脚本 + `viewer.js`） | ⭐ **内容填充主战场** |
| `public/works/` | 作品图片目录（按卡片编号分文件夹） | 放图片 |
| `avatar.png` | 头像（当前为 400×400 纯白占位） | 换真实头像 |
| `scripts/pack.mjs` | `npm run pack`：打部署 zip | 发布 |
| `scripts/snapshot.mjs` | `npm run snapshot`：源码快照 | 留退路 |
| `AGENTS.md` | AI 协作规则（结构 + 命令 + 禁止事项） | 开新 AI 会话自动读 |
| `vite.config.js` | 构建配置（`base: './'`） | 一般不用动 |
| `dist/` | 构建产物（自动生成） | 部署时上传的就是它 |

## 🚀 本地运行

```bash
npm install        # 安装依赖（第一次）
npm run dev        # 开发服务器 → http://localhost:5173
npm run build      # 生产构建 → dist/
npm run pack       # 构建 + 打包部署 zip（portfolio-showcase.zip）
npm run snapshot   # 源码快照 → backups/source-YYYYMMDD-HHmm.zip
```

- Windows 下也可双击 `start-dev.bat` 启动
- 改完文件保存 → 浏览器自动刷新；**没变化就按 `Ctrl + F5` 强制刷新**
- 日常改动的推荐流程：**把需求直接告诉 AI**（见[提示词模板](#-交给-ai-改的提示词模板)），本地确认后再发布

## 📝 内容修改指南

### 1. 全站文案总配置

> 提示：`index.html` 里也有同名文字，但启动时会被 `content.js` 覆盖 —— **改 `content.js` 就对了**。

| 想改什么 | 键 | 当前值 |
|---|---|---|
| 浏览器标签页标题 | `site.title` | `作品集展示` |
| 封面书名（自动拆成字块） | `site.cover.titleChars` | `['李','建','涛']` |
| 封面副标题 | `site.cover.subtitle` | `Portfolio Showcase` |
| 封面提示字 | `site.cover.hint` | `点击打开` |
| 左页头像 | `site.about.avatar` | `./avatar.png` |
| 左页品牌标题 | `site.about.brandTitle` | `My Portfolio` |
| 左页署名 | `site.about.brandSubtitle` | `李建涛` |
| 问候语 | `site.about.greeting` | `你好！👋` |
| 欢迎语段落（数组，一行一段） | `site.about.intro` | 3 段 |
| 联系方式提示语 | `site.about.contactHint` | `想交流或了解更多？欢迎联系我 ☕` |
| 联系方式按钮文字 | `site.about.contactLabel` | `联系方式` |
| 右下角关闭按钮 | `index.html` 的 `#closeBookBtn` | `✕ Close` |
| 左下角使用说明按钮与说明卡文案 | `site.help`（标题、5 条条目、小贴士、跳转链接） | 见 `content.js` |

### 2. 顶部书签

文字在 `content.js` → `site.bookmarks`，名字随便改，**key 不要改**（是逻辑标识）：

| 位置 | 现在的名字 | 对应卡片分类 |
|---|---|---|
| `data-filter="all"` | 首页 | 显示全部 00–08 |
| `data-filter="button"` | 内容1 | 05–08（按钮类） |
| `data-filter="preloader"` | 内容2 | 03–04（加载类） |
| `data-filter="page-transition"` | 内容3 | 02 |
| `data-filter="scroll-transition"` | 内容4 | 01 |
| `data-filter="scroll-trigger"` | 内容5 | 00 |
| `data-filter="navbar"` | 内容6 | 暂无卡片 |

- 改分类归属：改 `components.js` 里的 `tags`
- 分类页左右标题（`标题0` / `标题1`）：`site.pages.categoryLeftTitle` / `categoryRightTitle`
- 首页右页标题：`site.pages.homeRightTitle`

### 3. 右侧便签

文字在 `content.js` → `site.stickyNotes`，4 个便签对应 `data-action`：

| 便签 | `data-action` | 行为 |
|---|---|---|
| 作品展示 | `showcase` | 只留字样 → 翻到空白干净页 |
| 内容1 | `submit` | 翻开独立空白页 |
| 内容2 | `content2` | 翻开独立空白页 |
| 内容3 | `content3` | 翻开独立空白页 |

> `contact` 不是便签，是左页的「联系方式」按钮，文字在 `site.about.contactLabel`。

### 4. 卡片清单与 9 张卡片位置

编号、描述、内容文件在 `content.js` → `site.cards`；分类、路径在 `components.js` → `registry`：

```js
// src/data/content.js
'curved-arc-carousel': {
  name: '00',                    // 卡片编号（页面左上角）
  description: '内容输入区域',     // 卡片描述
  contentFile: 'components/scroll-trigger/curved-arc-carousel/preview.html'
}

// src/data/components.js
{ id: 'curved-arc-carousel', tags: ['scroll-trigger'], path: './components/scroll-trigger/curved-arc-carousel/' }
```

| 卡片 | 目录 | 模板类型 |
|---|---|---|
| 00 | `components/scroll-trigger/curved-arc-carousel/` | 滚动弧形轨道轮播 |
| 01 | `components/scroll-transitions/messy-stacking-sections/` | 章节错落堆叠 |
| 02 | `components/page-transitions/transition-shrink-slide/` | 翻页缩放滑动 |
| 03 | `components/preloaders/train-flow-preloader/` | 列车式加载动画 |
| 04 | `components/preloaders/split-text-preloader/` | 文字分裂加载动画 |
| 05 | `components/buttons/magnetic-button/` | 磁吸按钮 |
| 06 | `components/buttons/liquid-gooey-button/` | 液态粘稠按钮 |
| 07 | `components/buttons/kinetic-text-button/` | 动态文字按钮 |
| 08 | `components/buttons/magnetic-glass-button/` | 磁吸玻璃按钮 |

### 5. 卡片内部内容

每个卡片目录里：

| 文件 | 作用 |
|---|---|
| `preview.html` | ⭐ **左侧预览显示的就是它**，文字、图片、卡片内容都在这里改 |
| `index.html` | 查看器外壳（左侧预览框 + 右侧标签页 内容1~内容4） |
| `src/` | 该组件的样式与动画脚本 |
| `viewer.js` | 右页内容渲染 |

- **改文字**：在 `preview.html` 里找对应中文（`内容展示`、`内容输入区域` 等）直接替换
- **换图片**：把图片放进 `public/works/<编号>/`，再改 `preview.html` 里的 `src`；现在是纯色 SVG 占位图（data URI）
- **右页内容**：`index.html` 里 `<div class="code-tab">内容1</div>` 对应的内容由 `viewer.js` 渲染，输出是**固定静态模板**（不可在线编辑、无本地保存）

### 6. 添加一张新卡片

1. 复制一个结构最接近的现成组件目录并重命名（例：`components/buttons/my-new-button/`）
2. 把里面的 `preview.html` 换成你的内容，`src/` 按需改，`viewer.js` 保留
3. `src/data/components.js` 的 `registry` 里加一条：

```js
{ id: 'my-new-button', tags: ['button'], path: './components/buttons/my-new-button/' }
```

4. `src/data/content.js` 的 `cards` 里加文案：

```js
'my-new-button': { name: '09', description: '内容输入区域', contentFile: 'components/buttons/my-new-button/preview.html' }
```

5. 保存后 `npm run dev`，页面里卡片自动出现（`vite.config.js` 会自动扫描 `components/` 下所有 html，无需额外注册）

## 🎨 界面与样式

### 全局变量（`src/css/base.css` 的 `:root`）

| 变量 | 当前值 | 作用 |
|---|---|---|
| `--bg-paper` | `#f4f4f0` | 纸张底色 |
| `--text-ink` | `#111111` | 主文字 / 描边墨色 |
| `--text-light-ink` | `#444444` | 次要文字 |
| `--accent` | `#ea4aaa` | 强调色（粉色） |
| `--stroke-width` | `3px` | 手绘描边粗细 |
| `--font-sketch` | `'Architects Daughter', '华文行楷', '楷体', cursive` | 手绘风字体（中文走行楷/楷体） |
| `--font-body` | `Inter, sans-serif` | 正文 |
| `--card-bg` | `#ffffff` | 卡片底色 |

改这里的值，全站一起变。纸张纹理（横线 / 方格 / 纯纸）在 `base.css` 的 `body`、`body.graph-paper`、`body.blank-paper` 规则里。

### 翻页速度（`src/js/animations.js`）

| 动作 | 时长 |
|---|---|
| 打开 / 合上封面 | 1.8s |
| 切换书签 / 翻页 | 2.0s |
| 点卡片进入查看器 | 2.5s |

对应 `turnPage(...)` 的 `pageDuration` 参数，以及 `duration: 1.8` 的动画配置。改大更慢、改小更快。

## 🖼 换头像与换图片

- **头像**：用新图覆盖根目录 `avatar.png`（建议 400×400 方图），同时复制一份到 `public/avatar.png`，并确认 `content.js` 里 `site.about.avatar` 路径一致
- **卡片里的图**：放 `public/works/<卡片编号>/`（例：`public/works/00/cover.jpg`），在 `preview.html` 里写 `<img src="./works/00/cover.jpg">`（`public/` 下内容构建时复制到 `dist/` 根目录）
- 建议图片压到 300KB 内、宽度 ≤ 1600px

## ☁️ 构建与部署

```bash
npm run build      # 只构建 → dist/
npm run pack       # 构建 + 打包部署 zip
npm run snapshot   # 改前/改后留一份源码快照
```

**部署步骤：**

1. 本地改完 → `npm run pack`（或 `npm run build`）
2. 把 `dist/` 里的内容推送到本仓库根目录（覆盖旧文件）
3. 仓库 **Settings → Pages** → Source 选择 `main` 分支根目录即完成

要点：

- GitHub Pages 部署的是**构建产物**（根目录 `index.html`、`assets/`、`components/` 等），**不是** `ui-components` 源码
- `vite.config.js` 已配置 `base: './'`（相对路径），**仓库名或子路径变化都不用改代码**
- 线上地址与仓库名一致：当前 `https://lijiantao0.github.io/portfolio-showcase/`（旧 `/my-website/` 已失效）
- 📌 zip 文件名 = 仓库名，写在 `package.json` 的 `website.repo`（当前 `portfolio-showcase`）；改仓库名时同步改这一项

## 🤖 交给 AI 改的提示词模板

直接复制改地名即可：

**改文案**
> 「打开 ui-components 项目，修改 `src/data/content.js` 里 `site.about.intro`（左页欢迎语）为：{新文案}，只改这一处，不要动其他。」

**改卡片编号 / 描述**
> 「把卡片 05 的编号改成 05-作品，描述改成『磁吸按钮演示』，改 `content.js` 的 `site.cards`。」

**改某张卡片里面的内容**
> 「修改卡片 05（`components/buttons/magnetic-button/preview.html`）里的标题为 {xxx}，说明文字为 {xxx}，其余不变。」

**换图片**
> 「把卡片 02 预览里的第一张占位图换成 `public/works/02/cover.jpg`，图片比例保持原样。」

**改样式**
> 「把全站强调色 `--accent` 改成 #3b82f6，并把封面标题字号加大一点，只动这两处。」

**改完统一发布**
> 「改完了，帮我 `npm run pack` 打包，并先 `npm run snapshot` 留个快照。」

改完记得 `Ctrl + F5` 强刷看效果；确认无误再构建部署。

## ⚠️ 注意事项（踩过的坑）

| 事项 | 说明 |
|---|---|
| 刷新后先 `Ctrl + F5` | 数据模块/样式有缓存，普通刷新可能看不到改动 |
| 动态按钮走「事件委托」 | 后生成的按钮（如联系方式）要用 `e.target.closest(...)` 绑定，否则点不动 |
| 不要给 `.flip-page` 加 `backface-visibility: hidden` | 会导致翻到背面的页面点不动 |
| 清空翻页内容只清子容器 | 不要写 `flipPage.innerHTML = ''`，应清 `#flipFrontContainer` / `#flipBackContainer` 内部 |
| 书签刷新残影 | 已用 `opacity: 0` 处理，不要改回用 `transform` 隐藏 |
| `emptyOutDir: false` | 构建不清空 dist（避免部分环境删目录被拦）；需要彻底清空时手动删 `dist/` 再构建 |

## ❓ 常见问题 FAQ

**Q：改了内容但网页没变？**
A：先 `Ctrl + F5`；还是没变就确认改的是当前项目目录、`npm run dev` 终端窗口没关。

**Q：预览页面改了没反应？**
A：有些组件的预览内容是直接写在 `preview.html` 里的（不是引用 `src`），要改 `preview.html` 本身。

**Q：能不能直接在页面上打字改内容？**
A：不能。网站是纯前端静态站，内容都在源码里 —— 让 AI 按提示词改，或自己改对应文件，改完构建上传。

**Q：网站换名字 / 换地址？**
A：改 GitHub 仓库名即可（Settings → Rename），代码不用动；再同步更新 README 与 `package.json` 的 `website.repo`。

**Q：为什么卡片还是 00、01 这些编号？**
A：编号就是 `content.js` 里 `site.cards` 的 `name`，想改成作品名直接改那里。

## 📦 模板下载

想拿这个网站当模板用？到本仓库 **[Releases（发行版）](https://github.com/LiJianTao0/portfolio-showcase/releases/latest)** 下载最新的 `portfolio-template.zip`（**template-v1.1**，无姓名的通用源码模板，内含使用说明与一键启动脚本），改个名字、换点内容就能部署成你自己的作品集展示。

**改造成你自己的网站，最少只需三步：**

1. `content.js` → `site.cover.titleChars` 换成你的名字、`site.about.brandTitle` / `brandSubtitle` 换成你的署名
2. 替换 `avatar.png` 头像，按 `public/works/README.md` 放作品图
3. `npm run pack` → 推送 `dist/` 到你的 GitHub 仓库 → 开启 Pages

## 📄 来源与致谢

本项目复刻自 [ITomPoland/ui-components](https://github.com/ITomPoland/ui-components)（原作者：**Tomasz Szmajda**），在原项目基础上进行了改造（全站中文化、内容模板化、翻页与查看器体验修复、去作者外链等）。

- 上游项目采用 **MIT License**（Copyright © 2026 ITomPoland）
- 本项目**仅作个人学习与非商业使用**，感谢原作者的开源分享

## 🗺 后续计划

- [ ] 替换头像 `avatar.png` 为真实照片
- [ ] 填充 9 张卡片为真实作品内容
- [ ] 自定义「内容1–6」与右侧便签空白页的内容
- [ ] 完善手机端翻页体验

<div align="center">

**如果这个项目对你有所帮助，欢迎点个 ⭐ Star 支持一下～**

</div>
