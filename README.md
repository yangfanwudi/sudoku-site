# 数独扫雷 · Sudoku Minesweeper

在线免费小游戏：标准 9×9 数独 + 扫雷式隐藏地雷。四种难度：经典（0 雷）、简单（5 雷）、困难（10 雷）、17 数（12 雷），外加每日挑战。

![数独扫雷首页截图](https://cdn.jsdelivr.net/gh/yangfanwudi/sudoku-site@b6a358c5622664096508731f16a59825b9d315ae/assets/screenshots/home-desktop.jpg)

线上地址：https://sudoku.vocabfan.online/

## 深夜排雷图 v2

本轮视觉改版（提交 e78cf64）把游戏卡做成一张被台灯照亮的「深夜排雷作业图」：深靛墨色的图纸底、黄铜仪器的金作为唯一主色、警示红只属于雷与错误；盘面是页面唯一主角，操作反馈发生在格子里和 HUD 状态槽，不再用「点确定才能继续」的阻断弹窗。

- **配色方向**：深靛墨底 + 黄铜金单主色。页面底为 `body.page-game` 的径向渐变（`#2a2450 → #0f0c29 → #08060f`），卡面 `#191545 → #110E30`，棋盘井 `#0E0B2E`；金色主色 `--sm-gold #FFC94D` / `--sm-gold-deep #F5A623`，用于选中框、主按钮、雷数徽标与状态槽；警示红 `--sm-err-c #FF8A7A` 与引爆红 `--sm-boom #E8412F` 只用于雷与错误。全部 token 挂在 `body.page-game`（style.css:995 起），文章页没有该 class，不受影响。
- **格子状态语义链**（CSS 书写顺序即优先级，低 → 高）：同行列宫 `.is-peer` → 宫检查通过 `.is-ok`（青色 ✓ 章）→ 同数 `.is-same`（暖金底）→ 已铲 `.is-dug`（青底 + 勾）→ 警示 `.is-hazard`（暗红底）→ 冲突 `.is-err`（红环）→ 暴露雷 `.is-mine` → 引爆 `.is-boom`；选中 `.is-sel` 是叠加层，不占底色通道，与冲突同现时让位给红环。
  - 选中 = **金色四角瞄准框**（`.is-sel::after`，2px、臂长 26%、`sm-lockon` 220ms 弹入），不改变格底；
  - 冲突 = **2px 红环**（`.is-err::after`）+ 玩家数字转 `#FF8A7A`，同行/列/宫重复的两格都标（含题目格）；
  - 同数 = **暖金底** `--sm-cell-same #5E4C1E`；
  - 警示 = **暗红底** `--sm-hazard rgba(236,72,49,.30)`（叠在格底上约 `#653053`）；
  - 已铲 = **青底** `--sm-dug rgba(64,214,170,.17)` + 未填数时右上角青勾（非颜色指示，满足 WCAG 1.4.1 不以颜色单独传意）。
- **反馈位置**：所有即时反馈改到 HUD 状态槽 `#sm-status`（`aria-live="polite"`，`statusSet(msg, kind, persist)`，index.html:472 起）与格子本身——默认 2.2s 后 240ms 淡出，需常驻的消息传 `persist`；不再弹出阻断式提示。胜利 / 失败 / 护盾 / 规则 / 战绩 / 二次确认等结果性弹层仍保留。
- **新增素材清单**：
  - `assets/hero-bg-v2.webp` — 首屏 hero 背景（右对齐 `cover`，`index.html:14` 预载；加载失败时由 `linear-gradient(90deg,#0F0C26,#191545)` 兜底）。
  - `assets/illu-sweep.webp` — 内容区「先推理，再铲雷」插图（`index.html:276`，1536×1024，懒加载）。

## 本地运行

```bash
python -m http.server 8080
# 打开 http://localhost:8080/
```

纯静态站点，没有构建步骤，没有后端依赖。

## 文件结构

- `index.html` — 游戏 + 首页内容
- `how-to-play.html` — 完整规则
- `strategies.html` — 数独技巧
- `about.html` / `privacy.html` — 关于与隐私政策
- `feedback.html` — 双语反馈页（mailto / Gmail / Issues）
- `style.css` / `sudoku.js` — 样式与游戏逻辑
- `assets/` — favicon、OG 封面与 README 截图（`avatar.png`、`social-banner.jpg` 为历史素材，当前页面未引用）
- `sitemap.xml` / `robots.txt` / `ads.txt`

## 已知限制

- **收录策略（有意为之）**：本站为 root 站 `vocabfan.online` 的镜像部署，全部页面 `<meta name="robots" content="noindex,follow">`，canonical / og:url 统一指向 root（如 `index.html:11`）。要让本子域独立参与索引，需同时改 noindex、canonical、og:url 三处并同步 root 站策略。
- **双仓手工同步**：本仓与 `websites/vocabfan-root` 是同一套内容的两份拷贝，改任何页面需两仓同步提交。
- **广告未启用**：`.ad-slot` 容器已预埋但为空，`ads.txt` 仅占位注释；接入步骤见下方「广告位」。
- **纯前端存档**：游戏进度只存浏览器本地，无账号、无云端同步；换浏览器或清缓存会丢进度。
- **无构建脚本**：README 提到的 `build-sudoku.mjs` 不在本仓库内（在作者的工作区），改广告配置前先找到它。

## 部署

推送到 GitHub，仓库 Settings → Pages → Deploy from branch `main` / root。站点地址：https://sudoku.vocabfan.online/

## 广告位

首页与文章页预留了 `.ad-slot` 容器，审核通过前为空、不显示。AdSense 发布商 ID 和广告单元 ID 统一在 `build-sudoku.mjs` 顶部的 `ADSENSE_PUB_ID` / `ADSENSE_SLOTS` 配置；填入后重建，脚本和 ads.txt 会自动生成。

## 内容与许可边界

- 数独规则本身属公共领域；本站文章（`how-to-play` / `strategies` / `17-clues` 等）为原创撰写。
- 代码与文章 © 2026 本站作者，未附开源许可证；如需转载或二创，请先通过 [反馈页](https://sudoku.vocabfan.online/feedback.html) 联系。
- `all.html` 收录的作品卡片链接到作者的其他站点，各站许可以其自身页面为准。
