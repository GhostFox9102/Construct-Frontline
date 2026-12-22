# 诺文斯克特别管制区 · 世界观互动沙盘 (v0.1.3)

《构装前线》独立世界观静态展示站点，整合 **塔科夫军用纸图**、**卫星战术图** 与 **可旋转 3D 军事地形沙盘** 三视图，支持桌面端与手机/平板触控设备，可直接托管部署至 GitHub Pages + Cloudflare Pages。

## v0.1.3 更新内容
- **3D 沙盘渲染修复**：修复 3D 容器样式注入与默认纸图模式下直切 3D 时卫星底图纹理缓存未初始化的问题。
- **2D 地图多点触控**：新增双指捏合缩放 + 同步双指平移、单指直接点选地标（扩大触控命中半径，无需悬停）、空白处双击聚焦放大，以及 `touch-action: none` 防页面误滚。
- **3D 沙盘多点触控**：新增单指旋转视角、双指捏合缩放 + 同步双指水平平移、双击拉近/复位、触控地标防误触拖动，并根据设备自动切换底部操作提示。
- **移动端适配优化**：使用 `100dvh` 适配移动端浏览器地址栏，窄屏下工具栏/图层栏/机位栏支持横向顺滑滚动，手机端默认折叠档案抽屉、点击地标自动弹出详情，粗指针设备自动增大触控按钮热区。

## 文件说明
- `index.html`：单文件独立站点（可直接打开或托管部署）
- `three.min.js`：本地化的 Three.js r128（3D 沙盘渲染引擎），站点完全离线可用，无任何 CDN 依赖
- `.nojekyll`：禁用 GitHub Pages Jekyll 构建，加快发布
- `build_tactical_map.py`：源码生成脚本（方便后续二次修改与重建；直接运行会在本目录重新生成 `index.html`，需 Python 3）

## GitHub Pages + Cloudflare Pages 快速部署
1. 将本压缩包内全部文件推送至 GitHub 仓库根目录（`main` 分支）。
2. 在 Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**，选择该仓库。
3. 构建设置保持空白（Framework preset: `None`，Build command 留空，Build output directory 填 `/`），点击部署并绑定自定义域名即可实现 `git push` 自动同步更新。
