# 架空世界编辑器（map_2）

## English overview

**Worldbuilding map editor** — a browser-based procedural map generator and interactive spatial editor for fictional worlds and game development.

- Generates regional or global terrain and derives climate, hydrology and biomes, with downstream updates when inputs change.
- Provides editing tools for coastlines, elevations, rivers, provinces, place names and other geographic features, with undo/redo and configurable world-generation rules.
- Supports PNG and game-data exports, browser-local persistence, and offline/PWA use.
- Built with TypeScript, Preact, Vite and geographic algorithms, with deterministic golden tests, CLI generation, benchmarking and browser smoke tests.

**Engineering focus:** spatial data pipelines, dependency-aware regeneration, reproducibility, interactive editing and performance testing.

**Run locally:** install Node.js LTS, then run `npm install` and `npm run dev`. Use `npm run test:fast` for the fast test suite and `npm run build` for type checking and production bundling. See the detailed Chinese documentation below.


给写架空世界的作者用的地图工具：几秒钟生成一片像真实世界的海陆（一块地区或整个星球），然后自己放岛、画陆地、涂生态、画河、划省份，名字自动起好，最后导出成整张地图的图片，或游戏能用的位图与表格。气候、河流、植被按物理规则推导，你改了一处，下游、下风向会跟着变。想要水晶丛林、血河、双子大陆这样的奇幻设定，可以给生态、河湖类型、星球形态写一小段脚本，存成库的文件给别人用。

## 一键开启

1. 先装 [Node.js](https://nodejs.org)（LTS 版）。
2. 双击 Mac 上的 `启动-Mac.command`、Windows 上的 `启动-Windows.bat`。Mac 第一次若提示“无法打开”：右键 → 打开。
3. 第一次会先联网装需要的组件（一两分钟），再打包一次（代码没变时以后不再打包），之后浏览器自动打开 http://localhost:5191 （打包好的程序，比开发服务器快，打开上次的世界直接从检查点恢复）。地图已经开着时再双击只是打开浏览器。用完关掉那个黑色窗口就停止。装组件失败时会自动换国内镜像再试一次。
4. Windows 上双击后报错或一闪而过：在项目文件夹的地址栏输入 `cmd` 回车，再输入 `node tools\launch.mjs` 回车。

**保存**：世界自动保存在浏览器里、按地址分开，所以地址固定是 5191。按 ⌘S（Windows 用 Ctrl+S）起个名字存进“世界 → 我的地图”（可以存很多个）；重要的世界再用“世界 → 导出世界文件”另存一份文件，换电脑、清浏览器数据时靠它。

**离线、装到桌面**（第一百零一轮）：这个地址打开过一次以后，程序就存在浏览器里了——没开那个黑色窗口、断了网也打得开，世界还在、能接着画（“更多”最下面写着“断网时也能打开这个页面”时就是准备好了）。Chrome、Edge 地址栏右边有“安装”的图标，点了它就像一个单独的应用，有自己的窗口和图标；iPad、iPhone 的 Safari 用“分享 → 添加到主屏幕”。更新了代码、重新打包以后，开着的页面不会被换掉：顶上出现“有新版本，重新载入后用上”，点“重新载入”才换。见使用说明“离线、装到桌面”。

**不兼容旧存档**：世界文件只认现在这一版，更早的版本保存的打不开（提示“旧版本的世界文件打不开”）。浏览器里上次自动保存的世界打不开时不会丢：原样留在“世界 → 留着的旧世界…”，能导出成文件、删除。

## 五分钟上手

界面学的是 Procreate：地图铺满全屏，按钮浮在上面，每一类调节只有一个固定的位置。一打开是**简单界面**，只露常用的工具、底图和设置；收着的地方末尾都有“还有 N 个”，想一直都露着就开“更多 → 偏好 → 完整界面”。

| 位置 | 放什么 |
|---|---|
| 左上角 | **资源库**（文化、政体、生态、河湖、地名风格……都在这里改）· **世界**（新建世界、我的地图、保存、导出）· **更多**（历史、偏好、帮助）· **调整**（整个世界的气候、河流滑块）· 撤销、重做 |
| 右上角 | **指针**，**地形 · 气候 · 自然 · 水系 · 省份 · 地名 · 文化 · 国家 · 城市** 九类工具，然后是 **图层**（生成过人文时旁边还有地图模式） |
| 底部工具条 | 第一行：这一类常用的工具，“还有 N 个”点了露出别的，末尾“⋯”是更多设置。第二行：这个工具做什么、它的滑块和模式；选中的省份、地名、河、湖也在这里改 |
| 顶部中间 | 改完后的一句话 + 撤销 |
| 右下角 | “这里”：鼠标下是什么，点开看为什么 |
| 左下角 | 比例尺；旁边的尺子是量距离 |

1. **新建世界**：第一次打开就是六张缩略图，挑一张就开始（“世界 → 新建世界…”再开）。上面选“一块地区”或“整个星球”，“换一批”换六张；想先定世界的种类、大小、位置、地形、库、要不要人文，点“自定义…”。按 `?` 看帮助（能搜）。
2. **地形**：画陆地 / 海、放岛（按住拖出大小）、岛链、堆山 / 压低、重画；底部条右端的橡皮擦（E）擦回生成时的样子，吸管（I）取一处的设置。松手前就画出将来真实的海岸线。
3. **气候与自然**：涂冷暖干湿；“自然”里点底部条上的生态选一种去涂，“自然融入”让它真的长出来，涂不成的格画红斜线并说明原因。
4. **整个世界**：“调整”里拖冷暖、干湿、四季、河流多少、山挡风……每一下都能撤销。
5. **水、省份、地名**：画河（顺地势，或完全照着画的线走），点一下河、湖就选中它；省份可以剪、多选后合并、重新划分；地名可以改、圈一片起名、放一个点。
6. **保存与导出**：⌘S 存进“我的地图”；“世界 → 导出”里导出世界文件、整张地图的 PNG、当前画面的 PNG 或游戏文件包（.zip）。

常用键：触控板双指平移、捏合缩放；F 看全图；`[` `]` 调大小；⌘Z 撤销；⌘S 保存；Tab 只看地图；M 量距离；Esc 取消。全部见使用说明。

平板上（第一百轮，还没有在真机上试过）：一根手指用工具，两根手指移动、缩放，画到一半落下第二根手指这一笔不算，拿着点选的工具时长按钉住“这里”；没有键盘做不了的事屏幕上有按钮。见使用说明“触摸屏和平板”。

## 文档

- [使用说明](docs/使用说明.md)：界面、新建世界、整个星球、地形、气候、生态、水系、省份、地名、脚本、资源库、保存、导出、快捷键，以及“结果可以预料”的规则。
- [开发说明](docs/开发说明.md)：架构与文档索引；文件结构、测试、速度、各轮的设计在 `docs/dev/` 下分篇（改代码先看根目录的 `CLAUDE.md`）。
- [更新记录](docs/更新记录.md)：每一轮改了什么。

## 开发

```bash
npm install
npm run dev        # 开发服务器，默认 http://localhost:5173（.claude/launch.json 里用 5191）
npm test           # 全部测试（292 个文件、3350 个，约 17 分钟；含三分钟左右的“和地球比”慢测试）
npm run test:fast  # 改代码时常跑的那部分（跳过最慢的几个文件）
npm run golden     # 只跑金标准：提速、重构后结果必须逐值不变
npm run build      # 查类型后打包
npm run smoke      # 打包后在无头 Chrome 里走一遍（十六段：保存、出问题时、进度、触摸、离线……约 15 分钟，要装着 Chrome）
npx tsx tools/generate.ts --seed 3 --out out/seed3   # 命令行批量生成并导出
npx tsx tools/hash.ts                                 # 各层结果的哈希，核对 Node 与浏览器是否逐值一致
npx tsx tools/bench.ts --globe                        # 整个星球（新建的类地星球，6.26 万格）加工各步的耗时
node tools/bench-median.mjs 5 --against main -- --globe   # 与 main 对照，五次的中位数
npx tsx tools/realism-report.ts                       # 和地球比：高度、流域、河长、内流区、湖、高原、裂谷湖、海岸
```

自动化检查在 `.github/workflows/ci.yml`（推送、PR：查类型、常跑的测试、打包；每晚：全部测试、打包、冒烟）。

更多见 [开发说明](docs/开发说明.md)。

## 许可证

程序本身是 [MIT](LICENSE) 许可证（`Copyright (c) 2026 XLBen`）。

打包出来的 `dist/` 里带着下面这些第三方的库和字体（许可证照各自 `node_modules/*/package.json` 的 `license` 写；原文在打包时收进 `dist/THIRD-PARTY-LICENSES.txt`，跟着程序走）：

| 包 | 版本 | 许可证 |
| --- | --- | --- |
| `@preact/signals` | 2.11.3 | MIT |
| `@preact/signals-core` | 1.14.4 | MIT |
| `acorn` | 8.18.0 | MIT |
| `d3-delaunay` | 6.0.4 | ISC |
| `delaunator` | 5.1.0 | ISC |
| `fflate` | 0.8.3 | MIT |
| `lucide-preact` | 1.61.0 | ISC |
| `lxgw-wenkai-webfont` | 1.7.0 | MIT（网页字体的打包）；字体霞鹜文楷本身是 SIL Open Font License 1.1 |
| `preact` | 11.0.1 | MIT |
| `robust-predicates` | 3.0.3 | Unlicense |
| `zod` | 4.6.7 | MIT |

只在开发、打包、测试时用、不进 `dist/` 的：`typescript`（Apache-2.0），`vite`、`vitest`、`tsx`、`@types/node`、`@types/d3-delaunay`（MIT）。
