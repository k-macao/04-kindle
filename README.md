# 004 → Kindle（无需 Tesserae Cloud）

通过 GitHub Pages 发布 004 **构建后的报告正文**，KOReader 插件每 7 分钟检查一次并自动翻页。两种显示方式：**纯文本**（设备原生排版，轻量）和**页面截图**（真实排版、图表和表格都在，见 [docs/kindle-graphic.md](docs/kindle-graphic.md)）。不依赖 Tesserae 服务端或 Cloud 账号。已有的 Tesserae 插件如启用了自动刷新，请先停止，以免两者抢占屏幕。

> 当前是可安装的初版，尚未在 Kindle Oasis 1 或真实 GitHub Pages 部署上做端到端验证。必须先把下面的生成步骤接入 **004 仓库实际的 Pages 发布流程**；本仓库改动不会自动修改 004。004 自身最短计划约 5 分钟，且 GitHub Actions 可能延迟；一分钟只指设备的检查/翻页间隔，不代表数据每分钟更新。

## 1. 生成并发布报告

需要 Python 3，标准库即可。把本仓库的 `kindle_report.py` 和 `viewer.html` 放在 004 仓库的同一目录中。在 004 的 Pages deploy job 中，**所有正文构建和注入步骤之后、上传 Pages 构建产物之前**加入：

```sh
python3 kindle_report.py report.html --format text -o _site/kindle.txt
```

这里的 `_site` 是 004 的 Actions 构建流程中常见的输出目录，**不是本仓库（04-kindle）里已有的目录，也不需要手动创建或提交**；转换器会自动创建目标父目录。若 004 的 workflow 上传的是别的目录（例如 `public` 或 `dist`），就把 `-o` 改成那个实际上传目录下的 `kindle.txt`，并确认该文件确实包含在 Pages 上传产物中。

必须使用构建产物 `report.html`，不是 Git 中的原始模板。原有 Pages 任务发布生成目录后，设备默认读取 `https://k-macao.github.io/004/kindle.txt`。该地址根据 004 的 GitHub Pages 配置推定，文件发布前会返回 404；004 README 中还写有 `/03/`，请以实际部署为准。构建失败应阻止发布，避免误以为有新报告；转换器出错时不会覆盖本地旧输出。

也可用公开的 004 构建报告手动生成，再放到任何支持 HTTPS 的静态站点：

```sh
python3 kindle_report.py https://k-macao.github.io/004/ --format text -o kindle.txt
python3 -m unittest discover -s tests -v
```

不要将私密报告发布到公开 Pages。设备通过 HTTPS 请求，要求 KOReader 的 `ca-bundle.crt` 可用；重定向未启用，因此需填写最终的 HTTPS 地址。

### 字模式（EPUB，推荐）

截图再清晰也是图片：放大发虚、每轮刷新下几 MB、字号改不了。字模式把 004 正文清洗成
XHTML，再按它的写作套路重排（力量条目 → 标题 + 信号 + 分数；「归类 / 当次读数」→ 两列表格；
AI 解读 → 引用块；结论 → 结论框；数字加粗、涨跌带 ▲▼；章节带目录锚点），排版按页组织：
行情表格与章节导语（VIX 仪表、核心结论摘要等文字图表）装进卡片，数字统一加粗并加背景填充
突出，正文首行缩进、行距简洁，交给设备上现成的 KOReader 阅读器显示——文字矢量渲染，
字号/行距/边距全用 KOReader 自己的设置调，表格是真排版，文件只有几十 KB：

```sh
python tools/build_epub.py https://k-macao.github.io/004/ --out site   # 只用标准库
```

上传也可以用 `.github/workflows/refresh-epub.yml` 自动完成（每次定时运行（默认每 60 分钟）都会生成并推送一次；目录页第一行是本次更新时间，源数据时间超过 12 小时只给出警告，仍然推送）。它**抓一次**页面存成 `report-built.html`，EPUB 与 `kindle.txt` 共用这一份（分别抓两次的话，004 正好在中间发布，两种产物就会来自不同的构建），先跑测试、生成后用 `tools/check_no_status.py` 自检，**有状态类文字残留、站点外壳或乱码残留、或者正文行数异常就不推送**。
手动上传 `site/report.epub` + `site/epub.json` 时，插件里 **EPUB manifest URL** 指向
`site/epub.json`，**Display mode → EPUB (styled)**。每 7 分钟只拉一次几百字节的清单：
没更新就翻页，`generated` 变了才重下 EPUB 并从头打开。详见
[docs/kindle-epub.md](docs/kindle-epub.md)。

### 图形界面模式（页面截图）

纯文本丢排版；要看到和网页一样的版式，用 `tools/render_report.py` 把发布页按设备分辨率截成
每页一张 PNG，并生成 `site/report.json` 清单：

```sh
pip install pillow playwright && python -m playwright install chromium
python tools/render_report.py --out site
```

默认输出是电子墨水友好的 **白底黑字、铺满屏宽**：渲染时注入 CSS 去掉主题色/阴影/窄栏，正文按
`--zoom 1.25` 放大、行距 1.5、表格黑线（`--zoom/--line-height/--margin` 可调），切片后转 8 位
灰阶（`--color` 保留彩色，`--theme auto` 沿用页面原配色）。插件显示时整屏一张图、不显示状态栏，
图片与屏幕尺寸一致就 1:1 绘制，字不缩放所以最锐利；状态改由点屏幕的菜单查看。

上传 `site/`（不要传 `site/full.png`），插件里 **Display mode → Page images**、**Image manifest
URL** 填 `site/report.json` 的地址即可。详步骤、机型参数、切页规则和限制见
[docs/kindle-graphic.md](docs/kindle-graphic.md)。

## 每日新闻聚合 RSS（RSSHub）

报告是「每小时的判断」，新闻是「每天一次的一条 feed」。抓一轮 RSSHub（财经 / 政治 / 哲学思想），
英文条目自动配中文；DeepSeek 逐条生成线索链、资产影响矩阵和证据评级，再按影响、证据、新鲜度与
自选相关性选出每日前十，合成**一个标准 RSS 2.0**：`site/news.xml`。任何阅读器（含 KOReader 的新闻下载器）都能直接订阅：

```sh
python tools/fetch_news.py --out news_data.json          # 抓一轮 RSSHub 新闻
python tools/translate_news.py --data news_data.json \
       --cache site/news_zh_cache.json                   # 英文条目补中文
DEEPSEEK_API_KEY=… python tools/analyze_news.py --data news_data.json \
       --cache site/news_analysis_cache.json \
       --interests config/news_interests.json            # 影响/证据分析 + 自选优先级
python tools/build_feed.py --data news_data.json --out site   # → site/news.xml
```

日报 EPUB / 清单 / 纯文本（`news.epub`、`news.json`、`news.txt`）**不再自动产出**——工作流只生成 xml；
需要那本书时手动跑 `python tools/build_news.py --data news_data.json --out site`。

订阅地址：

```
https://raw.githubusercontent.com/k-macao/04-kindle/main/site/news.xml       ← 先试这条
https://github.com/k-macao/04-kindle/releases/download/news-feed/news.xml    ← Release 资产
https://k-macao.github.io/04-kindle/site/news.xml                            ← GitHub Pages
https://cdn.jsdelivr.net/gh/k-macao/04-kindle@main/site/news.xml             ← 被墙时用 jsDelivr
```

四条挂在不同主机上，设备上一条不通就换下一条。同一目录下还有两份「救急」文件：
`news-lite.xml`（60 条、摘要截断）和 `news-test.xml`（3 条，只验线路与证书）；两者仍保留完整 AI 情报，
路径把文件名换掉即可。每轮跑完会把这些 feed 的七个入口逐条取一遍，结果写在
`site/feed-mirrors.json`，设备报「內容下載失敗」时先看这份表。

**方程式新闻单独订阅**：在 KOReader 新闻下载器里再添加
`https://raw.githubusercontent.com/k-macao/04-kindle/main/site/eqn-news.xml`，设备会建立独立的
`koreader/news/方程式新闻` 目录；网络不通时用
`https://cdn.jsdelivr.net/gh/k-macao/04-kindle@main/site/eqn-news.xml`。

源目录在 `tools/news_sources.py`，25 条源（24 条 RSSHub 路由 + 1 条原生 RSS）分五组：财经快讯
（财联社电报、华尔街见闻的要闻/A 股/港股快讯、金十、同花顺、第一财经简报、新浪股市滚动）、
财经深度（华尔街见闻要闻、财新、格隆汇推荐与日热文、第一财经最新、财新周刊）、
全球市场与要闻（方程式新闻加密快讯，标题带 `【方程式新闻】` 标记；彭博市场、加密与经济）、
**政治与政策**（中国政府网最新政策、外交部发言人表态、联合早报国际、彭博政治）、**哲学与思想**
（Aeon 哲学、Psyche Ideas、爱思想最近更新）。政策、哲学类源更新稀疏，可以在目录里给单源写
`max_age_hours`（如中国政府网 168 小时、Aeon 336 小时），靠 `news_seen.json` 的指纹保证不重复推。挑的都是 004 那 49 条之外的站点，路由按 RSSHub 仓库里的
`route.path` 核对过。英文大站（路透、WSJ）实测在机房 IP 上取不到（Cloudflare / `antiCrawler`），
已经换成同域名下能用的中文源；换掉的原因都写在目录的 `note` 里。`build_feed.py` 每次会在日志末尾
列出这一轮的失败源与报错，持续失败就该换源。

**英文条目自动附中文**：`tools/translate_news.py` 分别检测英文标题和摘要（即使标题是中文也会翻英文摘要），
接口按 Google → Lingva → MyMemory 顺序回退，译文缓存在 `site/news_zh_cache.json`（同一句只翻
一次）。feed 里标题写成 `English Title｜中文：译文`，摘要是「中文：… 原文：…」。
翻译接口全挂也不挡出 feed——那一步在工作流里是 `continue-on-error`，自检会打出这轮还有几条
英文标题没配上中文。这里翻译的是 RSS 中抓取到的标题和摘要（摘要最多 220 字符），
不会抓取或翻译链接指向的完整文章；译文显示在 RSS 内容中，并非 KOReader 的划线备注。

**AI 情报与每日精选**：每条正文保留「线索→事实→推断→影响→验证」，并增加最多 3 个影响对象的
方向/期限/置信度、证据强度、报道内共识状态，以及不同发布方中的相近标题线索（不把转载当独立确认）。
`config/news_interests.json` 可编辑自选股、行业、主题和
精选条数；默认每日前 10 条会移到 feed 顶部并在标题显示 `【精选01·分数】`。评分公式与字段约束见
`docs/kindle-news.md` 第 1.2 节；只根据 RSS 标题和摘要，不输出买卖建议。

分工很明确：**抓取只负责按路由取回并归一化**（`news_data.json`），**合成只负责判断与输出**
（条目不足 10 条、xml 不自洽就退出码 1、不覆盖旧 feed）。一层是纯数据、一层是纯文件，改了模板
不用重抓。

每天 07:00（北京时间）由 `.github/workflows/refresh-news.yml` 自动跑：跑测试 → 抓取 → 英译中 →
DeepSeek 生成线索链/资产影响/证据评级 → 计算自选相关性与每日优先级 → 合成 xml → 自检
（可解析、条数、guid、中文配对、AI 情报完整、self 地址）→ 提交 feed 与状态/分析缓存。
每个源有五层退路，任何一层成功就停：**源站直连接口 → RSSHub 官方 `rsshub.app` → RSSHub 镜像
（`rsshub.rss.tips` / `rsshub.isrss.com` / `rsshub.cups.moe`）→ 站点原生 RSS → RSS-Bridge 公共实例代取**。
开工前先探一次 `/healthz`，官方实例对机房 IP 回 403 时自动排到队尾（日志会写原因），`RSSHUB_BASE`
可换成自建实例；同一实例连续失败 3 次就跳过，单源失败不影响别的源。每轮的「哪个源靠哪一层活着」
写进 `site/source-health.json`，也贴在 Actions 步骤摘要里；AI 分析缓存写入
`site/news_analysis_cache.json`。缺少 `DEEPSEEK_API_KEY` 或任一条分析失败时会明确降级为无分析 feed，
channel 写明原因；一半有、一半没有的夹生结果不会发布。详见 `docs/kindle-news.md` 第 0、1.2 节。跨天不重复：`site/news_seen.json` 记着最近 7 天推过的标题指纹，
昨天 20:00 的稿子今天不会再出现一次。

找不到路由的站点，用 **RSSHub Radar** 的规则去发现（`tools/radar_discover.py`：先查实例的
`/api/radar/rules/{域名}`，没有规则就找站点自带 RSS）；抓取时哪条源挂了，日志里会直接给出 Radar
建议的替换路由，但**不会自动换源**——确认后才改目录。

订阅：KOReader → 工具 → **新闻下载器**（News downloader）粘上面的地址；或丢给 NetNewsWire /
Feedly / Reeder。插件那套「News subscription」读的是 `site/news.json`，工作流已不再生成它——
想继续用就手动跑 `build_news.py` 并自己提交那三个文件。详见
[docs/kindle-news.md](docs/kindle-news.md)。

## 同花顺行情面板（hithink-finance）

从同花顺官方 GitHub 仓库 [Hithink-Tech-Org/Financial-API](https://github.com/Hithink-Tech-Org/Financial-API)
的金融数据服务抓 A 股行情（13 个宽基指数 + 91 个行业板块 + 全 A 5584 只的涨跌统计
+ 当日涨停池 + 板块日 K），港股走腾讯公开行情，排成四份产物：`site/stocks.json`
（清单+数据）、`site/stocks.html`（浏览器卡片仪表盘：市场概览 / 指数小卡 / 板块密集卡 /
港股 / 涨停表 / **板块轮动 RRG 四象限图**）、`site/stocks.epub`（Kindle 字模式卡片版）、
`site/stocks.txt`（纯文本回退版）。统一 API Key 放在仓库 Actions Secret
**`THS_API_KEY`** / **`THS_KEY`**（官网 <https://fuyao.aicubes.cn/admin/> 创建），
不写入仓库。GitHub Actions 的 cron 在本仓库被限流到每天 3–4 次（实测：配了每 15
分钟，4.2 小时内 0 次触发；连每小时任务的实际间隔都是 4–10 小时），所以工作流改成
「一次触发、自己在 runner 里跑满交易时段」：A 股交易时段（北京时间 09:00–15:55）
每 15 分钟一轮，预算用完再 `workflow_dispatch` 交接下一棒；Kindle 插件与
网页面板每 7 分钟检查一次清单，`generated` 变了才刷新。面板抬头会写「N 分钟前 /
盘中 / STALE」，一眼能看出数字是不是最新的。本地要真正的 60 秒一轮：
`HITHINK_FINANCE_API_KEY=… python tools/fetch_stocks.py --loop 60 --build`。
面板的量化分析段是**板块轮动 RRG**：策略来自 GitHub
[hugo2046/QuantsPlaybook](https://github.com/hugo2046/QuantsPlaybook)（券商金工研报复现）
的「相对旋转图 RRG 行业轮动」，用同花顺的板块日 K 算出 91 个板块在
「相对强度 × 相对强度动量」四象限里的位置（领先 / 改善 / 滞后 / 疲软）、今日象限迁移
和信号 A 名单——涨跌幅排序看不出的「刚开始转强 / 强弩之末」由它补上；板块日 K 不够
（历史接口失败或只回了十几根）时这一段自动退成**单日横截面**：涨跌分布、量价、涨停题材
与今日读数，不会整块消失。公式照原仓库的
`factor_algo.py` 逐行搬成标准库版（`tools/sector_rrg.py`），没有 pandas 依赖，
warm-up 行数也照它的算法说明核过；参数默认研报口径 220/60/20，日 K 不够时自动退短窗
并在面板上写明。清单在 `tools/market_watchlist.py`，详见
[docs/kindle-stocks.md](docs/kindle-stocks.md)。

板块情绪 **EW-SDM**（单日横截面）：策略来自
[autumn-go/strategy-factor-dashboard](https://github.com/autumn-go/strategy-factor-dashboard)
的 `ews_engine.py`，用本轮全 A 快照、涨停池和成分股算每个板块的「涨跌幅 × 情绪 × 连板杠杆」，
实现在 `tools/ew_sdm.py`；没有炸板数据，所以负反馈规则不生效。详见
[docs/kindle-stocks.md](docs/kindle-stocks.md) 第 6b 节。

指数择时 **ICU 均线 + QRS**：策略来自 GitHub
[hugo2046/QuantsPlaybook](https://github.com/hugo2046/QuantsPlaybook)
的「C-择时类」（ICU均线、RSRS 择时），用宽基指数日 K 的最高、最低价和收盘价算每个指数的
ICU 状态（收盘上穿买、下穿卖）和 QRS 状态（上穿 +0.7 开、下穿 -0.7 平），实现在
`tools/timing_quants.py`（标准库，Siegel 重复中位数自己写，已对照 scipy 与原仓库
`QRSCreator` 核过数）。详见 [docs/kindle-stocks.md](docs/kindle-stocks.md) 第 6c 节。

### 结果卡 · 量价分析 · 四工具数据

面板首屏只放结果卡，不再铺方法说明：**市场状态、量价结论、真承接、派发预警、强弱结果、
赚钱主线**，随后是**聪明钱命中、机构共识、半导体景气、算力与采用、组合收益、宏观覆盖**。
RRG 可用时作为额外轮动结果卡显示；JSON 仍保留全量底层字段。数据口径与反查命令见
[docs/kindle-jrglobal.md](docs/kindle-jrglobal.md)。

## 2. Kindle 安装与使用

1. 已越狱的 Kindle 安装并启动 KOReader。将 `octopus004.koplugin` 文件夹完整复制到 `koreader/plugins/`，重启 KOReader。部署方式见 [docs/kindle-ssh.md](docs/kindle-ssh.md)：USB 直连用 `tools/kindle-usb.sh`（Windows 用 `tools/kindle-usb.ps1`；`--install` / `-Install` 直接拷入，无需 SSH），联网用 `tools/deploy-plugin.sh`（KOReader 自带 SSH 服务，默认端口 2222，无需另装 usbnet）。
2. Tools → **004 Report** → 按显示模式填地址：**Report URL**（纯文本）、**EPUB manifest URL**（字模式）、**News manifest URL**（每日新闻）、**Stocks manifest URL**（同花顺行情面板）或 **Image manifest URL**（截图），再用 **Display mode** 选 text / epub / news / stocks / page images。选择 **Show report** 开始。
3. 每 7 分钟检查一次报告并翻到下一页，末页回到首页。点击屏幕可手动翻页、立即刷新、查看状态或停止。停止会恢复原有屏保设置。
   **自动阅读预设默认是取消的**：装好后不会自己开始，要手动 **Show report**；想让它在启动 KOReader 时自己跑，在 004 菜单里把 **Auto-start on launch** 打开（默认 `off`）。手动 Stop 之后即便这一项是 `on`，下次启动也不会自动开始。插件不会改动 KOReader 自己存下来的自动翻页（autoturn）预设——它只在 004 开始跑之前让当前的 autoturn 暂停，避免两个「自动」抢屏幕；004 停止后你原来的设置照旧。
4. 有硬件唤醒时尝试使用 KOReader 唤醒管理器；否则保持设备唤醒并使用软件计时。是否支持取决于 Oasis 1 的 KOReader 构建。Wi-Fi 保持开启；联网和翻页会增加耗电（检查间隔 7 分钟，见 `main.lua` 的 `INTERVAL`）。

### 自动开始死循环 / 设备被困住时的脱困

自动开始（Auto-start + EPUB 模式）曾经会反复重开同一本书：插件重新 init → `start()` → `showReader()` → 换掉 ReaderUI → 又 init。0.8.0 起有三道闸，正常情况下不会再发生：

- **一个进程只自动开一次**：`session_started` 是进程内标记，`showReader()` 之后重新 init 也不会再自动 `start()`；
- **同一本书不重复打开**：`auto_opened_doc` 记在设置文件里，`openDoc()` 发现当前文档已经是它就只记一条 `logger.dbg`，不再调 `showReader()`；只有手动 **Show report** 才会重置这个标记；
- **后台壳**：`ensureSession()` 挂一个不可见、不挡触摸的 widget 收 `onResume`/`onSuspend`，ReaderUI 被换掉后 5 秒自动重挂，定时器和菜单不会留在已经消失的界面里。

万一还是被困住（界面不停跳、进不去菜单），**先完全退出 KOReader**，然后任选其一：

1. **改设置文件**（USB 挂载后 `F:\koreader\settings\octopus004.lua`）：把 `["autostart"] = true` 改 `false`，删掉/改假 `["autostart_resume"]`、`["enabled"]`、`["auto_opened_doc"]`；如果一直重开行情那本书，再加 `["display"] = "text"` 并删 `["stocks_epub_file"]` / `["stocks_epub_file_name"]` / `["stocks_epub_sig"]`；
2. **写一个紧急停止**：在同一个文件里加一行 `["emergency_stop"] = true`，插件会彻底静下来（`init()` 直接返回），之后可以在 004 菜单里关掉它或删掉这一行；
3. 想从头来就把 `octopus004.lua` 删掉（设置重置为默认：不自动开始、纯文本模式），URL 需要重填一次。

顺手把 `koreader/octopus004-stocks-card-*.epub` 这些缓存书删掉也行，下一轮会重新下。

请求失败时保留并轮播本地上次成功内容；文本模式顶部显示 `OFFLINE / CACHED`，图片模式整屏无状态栏，
失败会弹一次提示、详情见菜单 `Status`；状态菜单可查看错误和最近成功检查时间。

### 地址连不上时（`network failure`）

本仓库没有开 GitHub Pages，公开可取的只有
`https://raw.githubusercontent.com/<owner>/<repo>/<ref>/<path>`——这个域名在部分网络里会被拦，
设备上就只显示一句 `network failure`。插件现在：

- **自动换镜像**：`raw.githubusercontent.com/…` 会先试
  `https://<owner>.github.io/<repo>/<path>`（仓库开了 Pages 才有；它和你读 004 报告用的是同一个域名，
  没开时只是一次很快的 404），再试 `cdn.jsdelivr.net` / `fastly.jsdelivr.net` / `gcore.jsdelivr.net` /
  `testingcf.jsdelivr.net` 上的同一份文件（`https://<cdn>/gh/<owner>/<repo>@<ref>/<path>`）；
  反过来填 jsDelivr / Pages 地址时也会回退到 raw。清单和 EPUB 都走这条路，正文的相对路径以
  **真正成功**的那个地址为基准；
- **一个框填多个地址**：空格、逗号、分号或换行分隔，按顺序试，全部失败才报错；
- **说清楚卡在哪**：状态页与弹窗给出每个地址的失败原因和一句提示（DNS 被拦 / 超时 / TLS 证书 / HTTP 4xx）；
- **菜单 → Check URLs (network)**：用 10 秒超时把每个候选地址单独试一遍，直接告诉你这台设备上
  哪个地址能用（jsDelivr 会缓存分支内容，自动刷新会带一个每分钟变化的查询串尽量绕开）。

网络恢复后下一次 7 分钟的检查会自动重试，不需要重启 KOReader。成功检查时间不是源数据时间，报告开头的转换时间也不是源数据时间，数据新鲜度以报告正文中的行情/采集时间为准。KOReader 退出、关机、网络故障或系统休眠等可能中断刷新。屏幕上的内容可能是旧的，不能用于需要实时数据的决策。

## 内容范围

纯文本模式提取 `<main>` 中可见文本并按源顺序排版，表格转成文本；交互按钮、脚本、导航、图片、图表和链接目标不保留，只由网页后续 JavaScript 生成的内容也不会提取。要保留版式、表格和图表，请用图形界面模式（页面截图）：它按设备分辨率渲染真实页面，但同样不能交互。网页正文较长时，一分钟一页可能需要很久才能轮完；实际能否完整显示及中文字体效果需要在设备上验证。文本输出超过 2 MiB 会拒绝生成，避免设备资源耗尽。

### 正文全留，状态类文字不要

纯文本与 EPUB 两种字模式都按同一套规则过滤：**报告正文一律完整保留**（行情表、五大力量与分数、宏观/港股/大宗快讯的标题与摘要、AI 解读、49 个社区源的摘录与量化指标、AI 预测与历史结算、核心结论），只删掉「这台机器这次跑得怎么样」的状态类文字：

- 界面与运行提示：微信推送框（`微信推送 · …`、`点击下方按钮…`、`STATUS > …▌`）、筛选 chips（`49 SOURCE FEEDS`）、`抓取中` / `加载中` / `正在推送` 一类字样；
- 逐源抓取状态：`抓取状态：当次未获取（原因）…`、`当次实抓 · 端点 … · 36 ms · …`、`未获取原因：…`、`当次抓取成功，但时效窗口内没有可核验条目`、`… · 抓取核验 2026-11-06`、证据行 `2026-11-06T11:44:52Z · … 本次匹配 3 条，展示 3 条`、`未提供站内热度指标 · …`；
- 本次构建的汇总与缺口：`11/12 项同步成功 … · 抓取于 … · 核验日期 …`、`宏观快讯 301 条入库 · …`、`数据缺口：…`、`量化平台接口 2/11 可用 · … 9 个接口本次自动降级`、`窗口内无匹配快讯的小节：…`、`本次判定：…`；
- 产物缺失时的构建兜底占位：`今日未获取`、`待构建注入`、`运行 python3 …`、`恢复命令：…`。

「未获取」的源**保留源名**（`❄️ 02. 雪球网`），只去掉状态标签、原因与核验时间，49 源清单因此仍是全的。口径说明与方法论注释属于报告内容，**保留**：`口径：…`、`指标口径：…`、`▶ 词库极性与摘录说明：…`、`注：本节结论…`、`⚠️ 风险提示`、`扫描时间 / 行情日期 / 数据覆盖`、`◆ 行情快照 · … · 2026-11-06 22:57:20 UTC` 这类时间戳行（源数据时间还要靠它判新鲜度：优先读「扫描时间」，上游 2026-11-06 换模板删掉该行后改读页面构建戳，只读到交易日时目录页如实写「源数据日期」，不把补出来的午夜显示成精确时刻）。规则写在 `tools/build_epub.py` 与 `kindle_report.py` 的 `STATUS_*` 常量里，两边必须逐条一致，`tests/test_status_filter.py` 会比对；EPUB 清单 `site/epub.json` 的 `status_removed` 记录这次删掉多少块。图形界面模式是整页截图，页面上有什么就显示什么，**不做**这层过滤。

### 只要正文：抓回来的内容先判断

社区摘要直接来自各站公开页的抓取文字，抓回来的常常不是文章正文。两种字模式在状态过滤之外
再过一道**正文判定**，只认「站点外壳」和「编码坏了」，不认「看起来像废话」：

- 结构：`class` / `id` / `role` 命中导航、页脚、侧栏、评论、分享、订阅、广告、cookie 条、
  分页、二维码、备案这类外壳的**整块删**；`<main>` 里的 `<nav>`、`<aside>`、`<footer>` 同样整块删；
- 文字：把一行按空格 / 竖线 / 中点切成小段，站壳分段占七成以上字符的整段删；版权、
  备案这类字样出现在没有句读的一整行里也整段删；一行里导航词扎堆（中文 ≥6 个，或英文
  `Home` / `Login` / `About us` 这类 ≥3 个）又不带句子收尾的，当成抓下来的导航条整段删；
- 行内：正文和页脚挤在同一段里（`…正文… 查看更多`）时，只切掉站壳那几节，正文留着——
  按空格切分只切「紧挨汉字」的空格，所以英文正文不会被 `comments`、`home` 这种词切碎；
- 乱码：替换符 `U+FFFD`、控制符、私用区、缺字形方块（`□□□`）、UTF-8 被当单字节解出来的
  双字节垃圾（`Ã©`、`â€`、`æ–‡`）、GBK 的「锟斤拷」、连片高位 Latin-1（GBK 中文被当
  latin-1 读出来是 `ÐÂÀË²Æ¾­`）→ 整段删，不留半句；零散坏字符与零宽字符顺手去掉；
- 解码：页面不是 UTF-8 时按它自己声明的编码再解一次，仍然解不出来就**报错拒绝生成**，
  宁可这一轮不推送，也不把一页乱码推给设备；过滤之后整份正文的乱码占比超过 2% 也拒绝生成。

实测：2026-11-07 那一版正文里混进了 4 段站点外壳（财联社首页导航 + 空数据占位、开盘啦首页
页脚与 ICP 备案、东方财富股吧导航、日本 Yahoo!ファイナンス检索页导航），全部被删；另有 1 段
新闻摘录尾部带「查看更多」，只切掉这一截。判定规则同样写在两个文件的 `BODY_*` / `CHROME_*` /
`GARBLED_*` 常量里，两边逐条一致，`tests/test_body_filter.py` 比对；EPUB 清单 `site/epub.json`
的 `body_removed` 记录这次删掉多少块非正文。仓库里已提交的 `kindle.txt` / `site/report.epub`
是加这道判定之前生成的（还有那 4 段站壳），下一次定时刷新会一起换掉。

## 开发与许可证

`kindle_report.py` 保留 `--format html`（默认）供之前的网页渲染实验使用；设备插件使用 `--format text`。`octopus004.koplugin/wake.lua` 和相关调度思路来自 [dmellok/tesserae-koreader](https://github.com/dmellok/tesserae-koreader)，插件按 AGPL-3.0-or-later 发布，许可证见插件目录。上游插件无需安装或运行。
