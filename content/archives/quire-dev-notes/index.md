---
title: "博客主题重做：从光幕到书帖，让人更想写，也更想读"
slug: quire-dev-notes
date: 2026-12-16 02:40:00+08:00
lastmod: 2026-12-16 03:42:00+08:00
draft: false
views: 0
cover: images/quire-dev-notes-cover.png
cover_caption: "从光幕到书帖 · shadcn 中性色 · 两天"
categories:
- theme
tags:
- Hugo
- Quire
- shadcn
- 主题开发
description: "从 Lumenveil（光幕）到 Quire（书帖）的两天：shadcn token 怎么从 tokens.json 生成、官网线上颜色和文档里给的不一样、19 个 CSS 文件去玻璃、archives 重做、娱乐页接 NeoDB，以及手机上糊成实线的 1px dashed。"
toc: true
---

12-14 下午把 hansen-web 换成 Tailwind v4 + shadcn（PR #49）。改完回头打开博客，还是 Lumenveil 那套毛玻璃。两个站并排放，像两个人写的。

换主题本来可以再等一等。hansen-web 那次把配色、字号、圆角整个重定了一遍，全都从 shadcn 的语义 token 推出来。再回头看博客，卡片上压着模糊，底色半透明，两套东西放一起对不上。

旧主题 Lumenveil 的仓库已经冻结。新仓库另开一个，叫 hugo-theme-quire，博客 `hugo.toml` 的 theme 字段改成这个名字。当天 15:09，新主题导进 blog，commit 2082ee2。代码是整层搬过来的，搬不动的部分留在旧仓库。

时间上很紧。12-14 导入，12-15 出 PR #1 的 token 层，接下来 PR #2 到 #15 一路排到 12-16 凌晨收尾。

下面按主题分节，PR 号不一定连着走。

## 名字

重新起名拖了一阵。Umbra 和 Vellum 都进过候选，都否了。Umbra 听着只讲暗色，Vellum 是羊皮纸的字面意思，撑不住一个还在长的主题。定在 Quire——书帖，一叠折好的纸。主题干的活就是这个：把零散的文章折成一本。

旧名字 Lumenveil 拆开是 lumen + veil：光，加一层遮在光上的幕。从光幕换到书帖，就是把那层幕拿掉，换成一叠能摊开的纸。

名字一定，仓库名、主题目录、README 就得一起改。

## tokens 从 tokens.json 生成

PR #1 只干一件事：把颜色收进一份 `tokens.json`。

`scripts/build-tokens.mjs` 读这份 JSON，写 `assets/css/components/tokens.generated.css`。文件头记一行 tokens-sha256，是 tokens.json 的哈希，扫一眼就知道生成物是哪一版。生成文件开头写着 do not edit，手改会在下次生成时被覆盖。

生成器分两个模式：

```
node scripts/build-tokens.mjs          # 重新生成
node scripts/build-tokens.mjs --check  # 生成物过期就非零退出
```

`--check` 给 CI 用。tokens.json 改了忘了重新生成，页面用的还是上一版的值，这种错靠眼睛很难看出来。stale 就直接 exit 1。

生成物里排的内容是固定的：先是语义 token，再是圆角、字体、几何，接着 `themeOnly` 里博客独有的那组（状态色、点赞、告警），然后是一长串旧名 alias，末尾是断点和 z-index 的刻度——断点三档，480、760、980。深色挂在 `:root` 上，浅色走 `html[data-theme="light"]`，两边各出一份。

组件样式表里还留着旧名字：`--bg-0`、`--ink-1`、`--glass-bg`、`--accent-*`。全量改名要动的地方太多，一开始就没打算做。生成器把这些旧名写成 alias，指到新的语义 token 上——`--bg-0` 对 `--background`，`--ink-1` 对 `--foreground`，`--glass-bg` 对 `--card`，`--line` 对 `--border`，`--accent-1` 对 `--primary`。改一次 `tokens.json`，所有读旧名的样式跟着变。

别名对着看还有几处不对劲的地方。旧主题的 `ink` 分了五档，`--ink-2` 和 `--ink-3` 现在都指到 `--muted-foreground`，两档重成了一样深。`--line-strong` 和 `--line-stronger` 也一起指到 `--input`。这些位置在页面里看着还行，就先没动。

语义 token 照 shadcn 那一套：background、foreground、card、primary、secondary、muted、border、input、ring。`tokens.json` 的 meta 里写了一句，色板要和 hansen-web 的 `tokens.json` 对齐，博客独有的放 `themeOnly`。文件顶上挂了 `$schema`，meta.version 是 2，编辑器里写错字段名能直接报出来。两个站共用一份源，改一处两边都动。

## 官网线上的颜色和文档里给的不一样

PR #3。

shadcn 的 docs/theming 里有一段代码块，是 `shadcn init` 会写进项目的值。照抄：浅色 `foreground` 是 `oklch(0.145 0 0)`，`primary` 是 `oklch(0.205 0 0)`。装上去和 ui.shadcn.com 一比，对不上。

打开官网 DevTools，看 computed style：

```
light  --foreground: oklch(0% 0 0)     --primary: oklch(0% 0 0)
dark   --primary:    oklch(0.922 0 0)  --accent:  oklch(0.371 0 0)
```

照线上改。浅色的前景和主色是纯黑，文档给的那组 0.145、0.205 是另一套。看文档看不出来，得去线上量。

PR #2 是另一处抄错：深色 `--border` 应该是 `oklch(1 0 0 / 10%)`、`--input` 15%，一开始写成 12% 和 16%。

## 去玻璃

PR #4，这轮改动最大的一版。19 个 CSS 文件里所有 `backdrop-filter`、`blur`、半透明表面都删掉，换成实心 token。

原来每个卡片、每个浮层底下都垫着 `--glass-bg`，再盖一层模糊。现在直接读 `--background`、`--card`、`--secondary`。层次靠 `--border` 和底色差拉开。删掉之后才发现，不少地方是拿模糊在分层的，边界一变实，该加边的地方就得补。

`--glass-border` 和 `--glass-shadow` 这两个别名没删，分别指到 `--border` 和一层很浅的阴影。名字还在，透明度没了。

浅色画布也动了。整页底色换成 `--muted`，`oklch(0.97 0 0)`，对齐官网首页的 `bg-muted`，也就是 `#f5f5f5`。顶部 480px 从 `--background` 往下渐隐。页面上头是白的，往下过渡到灰。同一个 `--muted`，浅色那组是 0.97，深色那组是 0.269，各算各的。

hansen-web 那边同步改了一份（#54）。

## archives 重做

PR #6。`layouts/archives/section.html` 和 `assets/css/components/archive.css` 一起重写。

页面按年份分组，用的是 Hugo 的 GroupByDate，按 `2006` 的格式切。标签和年份的 chip 筛选，从每篇文章的 front matter 现数，没走 `site.Taxonomies`——站点那边已经把 taxonomy 关了（下面会讲到）。标签那一排带计数，按文章数从多到少排。顶部四个数字：文章数、分类数、标签数、年份数。

筛选在前端做，chips 上挂着 `data-tag`、`data-year`，点哪个就按哪个筛。筛选面板在宽屏上直接铺开，窄屏收在一枚按钮后面，默认折叠。空状态做了一张卡片，筛完没东西时不至于只剩一片白。

PR #7 把行间分隔改成虚线。

PR #14 又改了一遍。`border-bottom: 1px dashed` 在手机上看着就是一条实线。1px 的线里再切虚线，落在屏上是 sub-pixel，糊成一整条。改成自己画：

```css
.archive-row {
  background-image: linear-gradient(90deg, var(--line) 0 6px, transparent 6px 12px);
  background-size: 12px 1px;
  background-repeat: repeat-x;
  background-position: 0 100%;
}
.archive-row:hover { background-color: var(--accent); }
```

12px 一个循环，实 6px 空 6px，换哪个浏览器引擎都一样。hover 用 `background-color`——`background` 简写会把上面那条渐变冲掉。仓库的 `scripts/` 里有个 `test-year-filter.py`，年份筛选改完拿它过一遍。

## 娱乐页

PR #9 到 #12。

条目在 `layouts/_partials/entertainment-items.html` 里拼出来，section 模板只负责渲染。构建时扫文章里的 `douban-card` 短代码，把 Douban id 抠出来，拿去 NeoDB 的 `/api/catalog/fetch` 换 `api_url`，再调 item API 取标题、封面、年份、评分。卡片链到 neodb.social。

抓取放在构建期，浏览器不用发这些请求，页面断网也能读。

文章里这么写：

```
{{< douban-card id="36154853" title="好东西" year="2024"
                 director="邵艺辉" rating="8.9" cast="宋佳、钟楚曦、赵又廷"
                 synopsis="..." >}}
```

id 是数字，签名里的别的参数都可以不传。

一个条目都没有的时候，导航项整个藏掉，不会留一个点进去是空的入口。有条目就按类型分组：电影、剧集、书籍、音乐。类型名有个小字典，movie 对电影，book 对书籍，music 对音乐，tv 对剧集。页面上方还有一条筛选，类型和年份各一排 chip。

海报固定 2:3，`object-fit: contain`。用 `cover` 会把竖版海报裁掉一块。评分浮层挪到封面右上角，原来压在底下的标题上。

有个 id 要跳过：`1292052`，《肖申克的救赎》。那是 `lumenveil-dev-notes-3` 里的一段示例短代码，写文章演示用的，没真看过。

站点侧顺手改了两处 `hugo.toml`：加 `disableKinds = ['taxonomy', 'term']`，把分类页和标签页关掉；文章头的标签从 `<a>` 改成 `<span>`。标签页没了，指向它的链接就成死链，所以改成 span。归档页那套 chip 筛选正好接上。

## douban-card 也换成 shadcn Card

PR #13。

底 `--card`，边 `--border`，圆角 `--radius-xl`（14px），阴影 `shadow-xs`。类型标签和 icon 用 `--secondary`，评分用 `--ink-1`。hover 只把边框换成 `--ring`。

封面 `box-shadow: none`，圆角 6px。旧的那两个绿、金变量，还有卡片左边那条渐变装饰条，一起删了。

短代码的 `cover` 参数还在：传了本地路径就不走网络，直接拿它当封面。NeoDB 上找不到的条目靠这个兜底。

## 零碎几处

PR #5 删掉首页的「探索主题」模块。那是给主题做展示用的，博客自己不需要。

PR #8：正文底部的上一篇/下一篇卡片，底色从 `--card` 换成 `--secondary`。shadcn 官网文档页底部的 Previous / Next 也是 secondary。

PR #15：README 中英双语重写（`README.md` 和 `README.zh.md`），24 张截图。浅色深色各一套，桌面 1440×1800，手机 390×1500，六个页面：home、archives、post、entertainment、friends、about。旧图删干净。`hugo.toml` 的 tags 里去掉 `aurora`、`glassmorphism`。

这两天 PR 几乎一事一个，连起来看是一条线：先把 token 层立起来，颜色对齐到官网，把玻璃拆掉，再重做两个列表页，补卡片样式和文档。顺序反过来会多绕一圈——颜色没定时改组件，等色板一改还得回来再改一遍。

十几个 PR 都 squash 合并，合并说明写英文，提交作者 Hansen1018。仓库根目录里还有 `verify.py` 和 `dark-check.py` 两个检查脚本，配色改完顺手跑一遍。

## 文件都在哪

改得最勤的是这几处：

```
tokens.json                                 颜色源
scripts/build-tokens.mjs                    生成器
assets/css/components/tokens.generated.css  生成物
assets/css/components/archive.css           归档页
layouts/archives/section.html               归档页模板
layouts/entertainment/section.html          娱乐页
layouts/_partials/entertainment-items.html  娱乐页取数
layouts/shortcodes/douban-card.html         豆瓣卡短代码
```

组件样式表都在 `assets/css/components/` 下面，改样式直接改那边，不动 `tokens.json` 里的语义值。

玻璃拆掉，纸摊开。剩下的就是写。
