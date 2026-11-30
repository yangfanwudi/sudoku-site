# 数独扫雷 · Sudoku Minesweeper

在线免费小游戏：标准 9×9 数独 + 扫雷式隐藏地雷。四种难度：经典（0 雷）、简单（5 雷）、困难（10 雷）、17 数（12 雷），外加每日挑战。

![数独扫雷首页截图](assets/screenshots/home-desktop.jpg)

线上地址：https://sudoku.vocabfan.online/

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
