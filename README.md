# 构装前线 · 世界观互动沙盘与开源战术百科 (v0.1.65)

在线站点规划：`https://constructfrontline.ghostfoxdev.top/`

## 双轨开源协议（Dual-Track License）

本项目采用**代码与内容分离**的双轨开源授权：

- **站点源码与脚本（MIT License）**：包含 `index.html`、`wiki/index.html`、`build_tactical_map.py` 及 `assets/*.svg` 等前端代码、交互逻辑、3D 沙盘渲染脚本与 SVG 徽标资源。详见 [LICENSE-CODE.md](./LICENSE-CODE.md)。
- **世界观设定与文本内容（CC BY-NC-SA 4.0）**：包含 `wiki/**/*.md`、`wiki/index.html` 内嵌的世界观设定文本、地标档案、势力资料、机体参数与原创设定。须署名、非商业性使用、相同方式共享。详见 [LICENSE-CONTENT.md](./LICENSE-CONTENT.md)。

> 部署说明：在仓库主页、页脚或二次发布页面中，请保留上述双轨协议说明（源码 MIT / 世界观设定 CC BY-NC-SA 4.0）及对应协议文件链接。

## 站点结构与路由

- **`/`（默认首页 `index.html`）**：诺文斯克特别管制区 2D/3D 互动战术沙盘（支持塔科夫纸图、卫星图、可旋转 3D 军事地形沙盘、移动端多点触控与 `?poi=` / `?mode=3d` 深链跳转），右上角设有 `世界观 Wiki` 入口直达 `./wiki/`，默认采用潜行者暗色 PDA 卫星战术图风格（可切换塔科夫纸图与 3D 沙盘），点击「收起档案」时保留顶部工具栏并让地图自动铺满下方全屏区域。
- **`/wiki/`（`wiki/index.html`）**：面向读者的游戏向战术资料库（Game Wiki），内嵌 35 篇模块化 Markdown 词条（按 `overview` / `locations` / `factions` / `constructs` / `mechanics` / `glossary` 六大分类整理），支持站内搜索、右侧属性卡与能力条、词条双向跳转及地图联动返回。
- **`/assets/`**：阵营独立 SVG 徽标（`logo-cob.svg` 契约局 `C.O.B.` / `logo-ward.svg` 守望者 `W.A.R.D.`）。
- **隐藏交互彩蛋**：
  - 侧边栏底部 `SYS.AUTH: [GUEST]`（或连续点击左上角 `NSCZ · WIKI` 徽章 3 次）可打开阵营认证终端，切换 `第三方未知频段接入 (GUEST)` / `C.O.B.` / `W.A.R.D.`（状态保存在浏览器 `localStorage`），解锁 10 个核心词条的阵营加密情报。
  - 快速连续点击顶部「百科首页」5 次可进入隐藏的创作者内部调试台（Debug 页，不出现在目录与搜索中）。

## 目录清单

- `index.html` — 首页战术地图与 3D 沙盘（MIT）
- `wiki/index.html` — 游戏向世界观百科前端（MIT；内嵌设定文本为 CC BY-NC-SA 4.0）
- `wiki/**/*.md` — 35 篇模块化世界观 Markdown 源文档（CC BY-NC-SA 4.0）
- `assets/logo-cob.svg`、`assets/logo-ward.svg` — 阵营 SVG 徽标（MIT）
- `build_tactical_map.py` — 战术地图构建脚本（MIT）
- `LICENSE-CODE.md` — 代码 MIT 协议
- `LICENSE-CONTENT.md` — 设定 CC BY-NC-SA 4.0 协议
- `CONTRIBUTING.md` — 贡献与二创指南
- `.nojekyll` — GitHub Pages 禁用 Jekyll 处理标识

## 部署指南（GitHub Pages + Cloudflare Pages）

1. 将本压缩包**根目录全部文件**原样推送至 GitHub 仓库（如 `main` 分支根目录），保留 `.nojekyll` 与相对目录结构（勿改动 `wiki/`、`assets/` 层级，否则 `./wiki/` 与 `../` 跳转会失效）。
2. **Cloudflare Pages** 连接该仓库：
   - Framework preset：`None`
   - Build command：留空
   - Build output directory：`/`
3. 如使用 **GitHub Pages**，在 Settings → Pages 选择 `Deploy from a branch` → `main` / `/ (root)` 即可。
4. 无需后端、无需 `npm install`、无需额外构建步骤，纯静态文件即可直接上线。
