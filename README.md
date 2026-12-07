# Pure Capsule — Minimalist Centered Capsule Theme for Obsidian

一套注重留白、居中阅读与圆角胶囊交互质感的 Obsidian 主题，配套轻量级界面与导轨增强插件。支持浅色（纯白纸页）与深色（哑光深灰）双模式，同时适配 Windows 与 macOS。

---

## 主要特点

### 1. 主题基础层（`theme.css`）
- **纯净统一画布**：去除繁杂背景色块与多余分割线，正文默认采用 `660px` 黄金居中行宽，滚动顶边平滑渐隐。
- **清爽排版细节**：无竖线极简表格、圆角代码块、柔和引用与属性面板、按需显现的细滚动条与底部状态胶囊。
- **支持 Style Settings**：可在 `Style Settings` 插件中直接调节居中阅读宽度、正文字号、行高，以及是否固定左右侧栏。

### 2. 配套增强插件（`companion-plugin/pure-capsule-companion`）
由于 Obsidian 纯主题仅支持 CSS，安装仓库附带的配套插件（**Pure Capsule Companion & Tree Rail**）可开启完整交互体验：
- **居中胶囊标签栏**：严格锁定窗口水平中轴，采用双层同步 `clip-path` 合成器滑块过渡，多标签自动等比收缩，右侧配备常驻的阅读/编辑视图切换与菜单胶囊。
- **磁吸流体工具坞**：将左侧工具栏与左右侧栏顶部按钮整合为圆角胶囊坞，带有二阶弹簧缩放与跟随式悬浮提示。
- **零重排侧栏收展**：左右侧栏采用恒定尺寸 GPU 图层过渡，展开/收起时不挤压中央正文；切换到白板、图谱等全宽视图时自动转为磨砂悬浮面板。
- **SVG 树形导轨与阅读进度轴**：左侧文件树绘制圆角分支导轨与可拖拽定位圆球；右侧目录实时跟踪正文滚动章节，驱动暖橙色弹簧进度游标。
- **交互卡片与超长笔记秒开优化**：在无 iframe 的 Shadow DOM 中渲染交互卡片，自动将大型内联卡片数据归档至隐藏目录并按视口提前预热加载，使数千行含多图/多卡片的长笔记保持百毫秒级打开速度。

---

## 安装方式

### 方式一：完整体验安装（推荐：主题 + 配套插件）
1. 前往本仓库右侧的 **[Releases](https://github.com/bokezzz/obsidian-capsule-theme/releases)** 下载最新版的 `Pure-Capsule-Full-Pack-v1.5.0.zip`。
2. 解压后将里面的 `themes` 和 `plugins` 两个文件夹直接合并放入你的库目录 `<你的知识库>/.obsidian/` 下：
   - `<你的知识库>/.obsidian/themes/Pure Capsule/`
   - `<你的知识库>/.obsidian/plugins/pure-capsule-companion/`
3. 打开 Obsidian：
   - 进入 **设置 → 外观 → 主题**，选择 **Pure Capsule**；
   - 进入 **设置 → 第三方插件**，刷新并启用 **Pure Capsule Companion & Tree Rail**。

### 方式二：通过 BRAT 仅安装/更新主题
1. 在 Obsidian 中安装并启用 **BRAT** 插件。
2. 打开命令面板运行 `BRAT: Add a beta theme for testing`。
3. 输入仓库地址：`https://github.com/bokezzz/obsidian-capsule-theme` 即可一键安装并跟随更新主题样式。
4. 如需完整导轨与流体胶囊交互，再将本仓库 `companion-plugin/pure-capsule-companion` 文件夹复制到 `<你的知识库>/.obsidian/plugins/pure-capsule-companion` 并启用即可。

---

## 插件功能独立开关

在 **设置 → Pure Capsule Companion & Tree Rail** 中，所有功能均支持按需单独开关：
- 流体 SVG 胶囊坞与居中裁剪标签栏
- 交互式卡片渲染
- 大型卡片数据自动外置加速
- 导出对话阅读气泡与图片灯箱美化
- 文件树与目录 SVG 弹簧导轨

---

## English Quick Start

**Pure Capsule** is a calm, centered Obsidian theme featuring pill-shaped chrome, borderless-vertical tables, and an optional high-performance companion plugin (`pure-capsule-companion`) for magnetic SVG docks, composited `clip-path` tabs, and spring-driven file/outline rails.

1. Download `Pure-Capsule-Full-Pack-v1.5.0.zip` from **[Releases](https://github.com/bokezzz/obsidian-capsule-theme/releases)** and extract `themes/` and `plugins/` into `<Your-Vault>/.obsidian/`.
2. Select **Pure Capsule** under *Settings → Appearance → Themes*.
3. Enable **Pure Capsule Companion & Tree Rail** under *Settings → Community plugins*.

## License

[MIT](./LICENSE)
