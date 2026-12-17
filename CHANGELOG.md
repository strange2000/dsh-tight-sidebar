<div align="center">

<h2>📜 变更记录 · Changelog</h2>

<b>🌐 语言 / Language</b>：🇨🇳 <b>简体中文</b>　·　🇬🇧 <a href="CHANGELOG.en.md"><b>English →</b></a>

</div>

> 一份「怎么走到今天」的完整记录。✅ = 维护者确认可用，❌ = 被推翻，⚠️ = 可用但埋了雷。
> 版本号是迭代序号，不是发布号 —— **正式发布从 `2.0.0` 起**（对应 v21），`2.1.0` = v22，`2.2.0` = v23，`2.3.0` = v31，`2.4.0` = v32，`2.4.1` = v33，`2.4.2` = v34，`2.4.3` = v35，`2.4.4` = v36，`2.4.5` = v37，`2.4.6` = v38。

---

## v38 · 35,513 B / 574 行 · `2.4.6` — 🩹 修 hotfix 规则括号 + harness 无浮动图标时的右侧空白带 ✅

v2.4.5 发布后用户实测两个问题：(1) DSH NEXT 上紧凑侧边栏整个失效；(2) deepseek harness 客户端底栏最右侧又出现空白占位。

- **失效根因（我写错的括号）**：v2.4.5 之后加的 11 条守卫规则选择器末尾少一个右括号（`:not(... *))` 应为 `*)))`），浏览器整条丢弃 → 在 DSH NEXT 上 hotfix 全部没生效。已修正，三处 `patches.css` 哈希一致（`732145b1…`），62 条规则括号全平衡。
- **harness 空白带根因**：v2.4.4/2.4.5 假设账号行右侧第一格被浮动图标占用，账号按钮固定 `right:48px`、`triggerRow padding-right:92px`。harness 的 `footerActions` 是空壳（只有用量卡、无浮动图标）→ 第一格没人占，空出 48px 空白带。
- **修法（守卫，只在无浮动图标时生效，不点名图标）**：仅当 `footArea` 内不存在浮动图标按钮时，把账号行图标按实际颗数 `right:6/48/90/…px`、`triggerRow padding-right` 按 48/90/132/…px 让位；有浮动图标的 DSH NEXT 保持 v2.4.4/2.4.5 原样，完全不受影响。实测 harness（1 颗图标）：图标 x230..266（右边 6px）、账号按钮 154→198px、右缘留 22px 空隙，空白带消失。
- **不涉及**：CSS 其余部分、预览图、README/CONTRIBUTING 结构均未改；版本 `2.4.5` → `2.4.6`；徽章/计数 → `2.4.6` / `38 (14 dead ends)`；本表映射补 `2.4.6` = v38（括号笔误不单列死路，属发布前自查）。

## v37 · 31,337 B / 552 行 · `2.4.5` — 🎯 图标锚点统一到 footArea，修好上下错位与账号悬浮框 ✅

v2.4.4 的结构计数定位在 DSH NEXT 的 harness DOM（侧栏 build `OpoS0a_`）上露出两个新问题：账号行里的远程图标锚在自己的 `triggerRow` 上，`footerActions` 里的另一个锚在 `footArea` 上，两处都写 `bottom:6px` 却差 4px 锚点 → 一高一低；账号菜单按钮 `width:246px` 撑满整行，hover 灰底压到右侧图标。用户报告「最底栏右侧图标上下错位 + 悬浮框压图标」。

- **实测根因**：`triggerRow` 自带 `position:relative`。账号行 Remote 图标 y=748、`footerActions` 的远程控制 y=752，同 `bottom:6px` 但相对不同容器 → 4px 落差。账号按钮 246px 宽 → hover 框盖住图标。
- **修法（仍不点名任何图标）**：`triggerRow` 改 `position:static` → 所有页脚图标统一锚到 `footArea`，同一右缘、同一个 y；`triggerRow` 按图标数预留 `padding-right`：基础 2 格 92px，第 3/4/5 个由 `:has(footerActions button:nth-last-of-type(3..5))` 自动 +42px → 134/176/218px。数量任意、自动让位。
- **实测**（Web GUI 量盒）：两个图标 x=188 / x=230、y 均为 752，完全齐平；账号按钮 246→154px，右缘留 24px 空隙；hover 框只包头像 + 昵称，不再压图标。
- 版本号 `2.4.4` → `2.4.5`；README / README.en 徽章 → `2.4.5` / `37 (14 dead ends)`，正文计数与徽章对齐（此前正文停留 35/13、徽章 36/14）；CONTRIBUTING 中英「36 版」→「37 版」；本表映射补 `2.4.5` = v37。v2.4.4 的结构方案被继承，未计入新的死路。

---

## v36 · 28,943 B / 517 行 · `2.4.4` — 🎯 页脚图标按结构「从右往左」排，不再点名任何图标 ✅

撤销 v2.4.3 的 `2k-harness`（`:has([class*="RemoteAccountEntry"])` + `padding-right:6px`）—— 那条按图标名贴合的规则在 DSH NEXT 上把文档流内的远程图标挤到 x≈240，与 2j 浮动图标（x≈230…266）撞成一团。用户明确要求：「不要钉死某个图标，以后加第三个也能自动排开；要的是从右往左排列。」

- **实测根因**：NEXT harness 的账号行 `triggerRow` 里有两个远程入口 —— 一个是被 2j absolute 到 `right:6px` 的手机图标，另一个是文档流内的 `dshRemoteAccountEntry`（电脑图标）。v2.4.3 把后者的 `settingsArea` padding 收到 6px，正好推去和前者抢同一角。
- **修法（零图标名、纯结构）**：账号行里「账号菜单 `:first-child` 之后」每个 child 内的按钮，一律 absolute 到 `footArea` 右缘，36×36 圆形，从右往左每格 42px（36 图标 + 6 间隙）；第 2~5 个用 `:nth-last-child(2..5):not(:first-child) button` 依次 `right:90/132/174/216px`。`:not(:first-child)` 保证账号菜单永不被当图标。数量任意、自动排开，以后加第三个图标无需改 CSS。
- **实测**（1280×800、280px 侧栏，Web GUI 量盒）：电脑图标 x182…218、手机图标 x230…266，间隙 12px 无重叠，均在「陌生壬」右侧靠右，从右往左手机→电脑。
- 版本号 `2.4.3` → `2.4.4`；README / README.en 徽章与计数 → `2.4.4` / `36 (14 dead ends)`；CONTRIBUTING 中英「35 版」→「36 版」；本表映射补 `2.4.4` = v36。

---

## v35 · 27,689 B / 496 行 · `2.4.3` — 🩹 修 harness 客户端账号行右侧空白 ✅

CSS 只加一条规则（11 行，+797 B）。上一版 `2k` 的让位值按老 DOM 写死 `padding-right:48px`，而新 harness 客户端把远程入口 `dshRemoteAccountEntry` 放进了 `settingsArea` 文档流内 —— 不是老 DOM 那种被 `2j` 浮到 absolute 的兄弟节点 —— 于是 `padding-right` 直接变成图标右侧的空白带。

- **实测**（Web GUI 量盒子）：账号区右缘 x=272；`padding-right:48px` 时远程图标停在 x=224，右侧空 48px（宿主默认 92px 时空 92px，加大到 90px 只会更靠左）。补丁里想把图标绝对定位到右下角的 `2j` 完全没命中：它的 `:not([class*="settingsArea"] *)` 把「位于账号区内部」的远程按钮排除了。
- **修法**：`footArea:has([class*="RemoteAccountEntry"]) settingsArea { padding-right:6px }` —— 图标本就在文档流内、无需让位，把内边距调小即可贴回右缘（图标落在 240…266，右留 6px）。老 DOM 不匹配 `:has(RemoteAccountEntry)`，仍走原来的 48px / 90px 让位规则，两条分支互不干扰。
- 版本号 `2.4.2` → `2.4.3`；README / README.en 徽章与计数 → `2.4.3` / `35 (13 dead ends)`；CONTRIBUTING 中英「34 版」→「35 版」；本表映射补 `2.4.3` = v35。

---

## v34 · 26,892 B / 484 行 · `2.4.2` — 🖼 浅色版预览海报补齐，`light` / `dark` 不再同一张 ✅

CSS 仍然一个字节没动（与 v32 / v33 相同：26,892 B / SHA `c3933ea4…b815be07`）。这一版只换预览图与文档：

- `skin/preview/light.jpg` 重做为**浅色底**海报（1280×640，88,632 B，SHA `c246efa3…`）：版式与深色版一致 —— 左边文案块（标题 / 副标题 / 三条省空间卖点 / 纯 CSS·零插件依赖·MIT 三个徽章 / 仓库地址），右边「改前 10 个面板各占一行」与「改后 2 行图标条 66px」两张卡片夹一个箭头。配色从深底换成浅灰蓝渐变底 + 白卡，卖点点标用蓝 / 橙 / 绿三色对应。
- `skin/preview/dark.jpg` 保持不变（深色底那张，95,815 B / SHA `9bba260a…`）。两图 SHA 现已不同。
- 海报源文件进仓库：`docs/poster-light.html`（13,219 B，纯 HTML/CSS + 内联 SVG 图标，无外部依赖）。改字改色后重新出图：
  `chrome --headless=new --screenshot=light.png --window-size=1280,640 --force-device-scale-factor=1 file:///…/docs/poster-light.html`，再按 88 质量转 JPG。
- 版本号 `2.4.1` → `2.4.2`；README / README.en 徽章与计数 → `2.4.2` / `34 (13 dead ends)`；CONTRIBUTING 中英「33 版」→「34 版」；本表映射补 `2.4.2` = v34。
- **更正 v33 的说法**：那两张图都是**深色底**海报，缺的是**浅色底版本**，并不是「需要一张暗色截图」。v33 条目里那句已在下面标注更正。

---

## v33 · 26,892 B / 484 行 · `2.4.1` — 🧹 只修打包与文档计数，CSS 一个字节没动 ✅

这一版不碰样式：`skin/patches.css` 与 v32 **逐字节相同**（26,892 B / SHA `c3933ea4…b815be07`）。改的全是「发出去的东西」：

- 发布包里混进了 `patches.css.v2.3.0.bak`（24,463 B 备份）—— 打包只收 `skin/` 下的正式文件，备份不进包。
- README / README.en 的徽章停在 `2.2.0` / `23 (10 dead ends)`，正文写「31 个编号版本」，里程碑表最后一行还标 v31「当前」—— 统一到 `2.4.1` / `33 (13 dead ends)` / v33。
- README 里「页脚依赖 `footArea / footerActions / settingsArea` 三个容器同时存在」与 v32 的事实矛盾（`footerActions` 实测 0 次出现），改成「`footArea` + `settingsArea`，`footerActions` 可缺失」。
- CONTRIBUTING 中英两份的「21 版迭代里 10 条死路」→「33 版迭代里 13 条死路」。

⚠️ 已知未修：`preview/light.jpg` 与 `preview/dark.jpg` 当时是同一张图（SHA 相同）。

> **更正（2026-12-14，v34）**：这两张都是**深色底**宣传海报，缺的是**浅色底版本**，不是「暗色截图」。v34 已补上浅色底那张，两图 SHA 现已不同。

---

## v32 · 26,892 B / 484 行 · `2.4.0` — 🎯 页脚容器整个没了，整排定位全部失效 ✅

现象：账号行右侧两枚图标贴着账号名、离侧栏右缘还差约 48px，右边留一条「有占位、没东西」的空带。

根因不是样式没加载，而是**选择器的前提消失了**：v2.3.0 的页脚规则（2b/2c 的 `right:-40 / 2 / 44 / 86` 阶梯）全部挂在 `[class*=footerActions]` 前缀上，而 DSH NEXT `2.0.25-next` 的 DOM 里这个容器**出现 0 次**（浏览器直读运行中 GUI 的元素盒：`footArea` 在，`footerActions` 不在）—— 阶梯一条都没生效，图标停在插件自己的默认位置。第二处：`settingsArea` 的让位写死 92px（按两枚图标算），实际只有一枚浮动图标，账号行被压到 172px，行内那枚停在 180。

改法（只加两条）：**2j** 不再认容器名，改认「在 `footArea` 内、又不在账号行/用量卡里」的按钮 → `position:absolute; right:6px; bottom:6px`，出现第二枚时用 `:has()` 让前一枚左移 42px（数个数，不依赖顺序或包装层）；**2k** 账号行让位按实际图标数给（1 枚 48px / 2 枚 90px）。

实测（280px 侧栏、内容右缘 272）：📱 192…228 → **230…266**（贴右 6px）；🖥 154…180 → 198…224；间距 12 → **6**；最右空带 44px → **6px**。

---

## v26–v31 · 24,463 B / 446 行 · `2.3.0` —— 🎯 图标「左偏」不是容器问题，是图标没居中 ✅

三个现象被连着打回三次，最后靠**浏览器直读运行中 GUI 的元素盒子**才定住：

1. 面板那一排图标整体比「工作区」标题靠左；
2. 「更多」（田字格+）比同列其他图标偏右约 20px；
3. 底栏两枚圆图标压到账号名文字上。

**误判链（值得记下来）**

| 轮次 | 做法 | 结果 |
| :--: | --- | --- |
| v25 | 点名 `panelEntry` / `moreAnchor` 两类名 | Web GUI 对齐，桌面 App「更多」仍偏 20px |
| v26 | 改通配压平两层 + 给 `panelList` 加 `padding-left:10px` | **改了等于没改** |
| — | 用 `CopyFromScreen` / `PrintWindow` 量窗口截图 | 抓不到 Electron 自绘的底栏，误报「页脚整块消失」 |

**真因**：v26 那条「里层压平」写的是 `[class*="panelList"] > * > *:not(button)` —— 而 `panelEntry` 的直接子元素除了 `button`，还有 `panelGlyph` 和 `panelTitle` 两个 `span`。它把图标本身一起设成 `position:static` + 32×32，等于把图标的居中定位打掉：`panelEntry` 已经在 x=18，`panelGlyph` 却被拽回 x=8。**所以外面加多少内边距都是白加——图标压根没在格子里。**

**修法**

```css
/* 只压 panelEntry 这一层，里层一个都不碰（v27 删掉了误伤的里层规则） */
body:not(:has([data-sidebar-collapsed])) [class*="panelList"] > * { /* 32×32，去 border-inline */ }

/* 图标本体：绝对定位 + 四边归零 + 自动外边距，逼回格子正中 */
body:not(:has([data-sidebar-collapsed])) [class*="panelList"] [class*="panelGlyph"] {
  position: absolute !important; inset: 0 !important; margin: auto !important;
  width: 16px !important; height: 16px !important;
}
```

图标回到 32px 格子正中后，第一列左缘落在 **18.3**，而「工作区」标题与工作区文件夹图标实测 **19** —— 天生对齐。**`panelList` 不需要任何 `padding`**（v29 的 5px、v30 的 0 都是在撤 v26 那个 10px）。

「更多」那枚是另一套结构，用 `> *:has(> button[aria-haspopup="menu"])` 把壳和内部按钮都钉成 32×32。

**页脚**：绝对定位的包含块右缘比 `footArea` 右缘少 46px（成因未确诊，疑似中间层还有右内边距），不去猜根因，直接把五档 `right` 整体减 46：`6→-40`、`48→2`、`90→44`、`132→86`、`174→128`。显示器图标右缘从 225.7 推到 **270**，侧栏右缘 272 —— 贴住了。

**悬浮多出来的那颗固定按钮**：官方 `SidebarRoot.tsx:96` 是 `{wide && canUnpin && …}`，只在有文字的宽版才渲染。我们这套图标条模拟的就是窄版，留着它等于在 32px 格子上叠第二个可点目标，必然压住图标，所以直接隐藏；取消固定走「更多」菜单。

> 教训有两条。① **Electron 窗口截图不可信**：`CopyFromScreen` 与 `PrintWindow`（三种 flag 都试了）抓同一个窗口，侧栏底部是纯空白，而用户屏幕上图标好端端在那——把"我没截到"当成"不存在"，白追了一轮。② **正解是打开 Web GUI 用浏览器量**：桌面端与 Web GUI 共用同一套渲染代码，`browser_screenshot` + DOM 盒子能给出精确到小数点后一位的坐标，比肉眼和像素扫描都准。

> 实测环境：Windows + DSH NEXT 桌面端（`0.2.3-alpha.4`）；Web GUI 1280×800、侧栏 280px 展开。

## v24–v25 · 321 行 —— 🔩 `0.2.3-alpha.4` 多出一层 38px 的包装 ✅

宿主升级后在 `panelList` 与 `panelRow` 之间新增了 `.panelEntry` 包装层，官方给它 `border-inline: 3px`，实测宽 **38px**（图标只有 32px）：选中底色与 hover 高亮画在这层上，比图标宽 6px，视觉上就是「背景块比图标胖一圈」。

v24 把包装层也压到 32px 并去掉那 3px 边框，让背景块与图标完全重合。v25 进一步点名 `panelEntry` / `moreAnchor` 两类——Web GUI 里对齐了，桌面 App 里「更多」仍偏 20px，于是有了 v26 的通配方案（见上一条）。

## v23 · 2.2.0 —— 🖼️ 皮肤卡片补上缩略图 ✅

之前这张本地皮肤在皮肤中心是一张「空卡片」：有名字和说明，但卡片顶部的缩略图区域是一片空白。

修法分两处：

- `skin/skin.json` 的 `preview` 字段指向 `preview/light.jpg` / `preview/dark.jpg`；
- 新增 `skin/preview/`，放一张 before/after 对照图（明暗色两套共用，皮肤中心按当前主题取用）。

皮肤中心后端把这个字段写进 catalog（`/api/skin-center/v2/catalog`），前端在卡片上渲染 `<img src="…/skins/tight-sidebar/preview/light.jpg">`。本地皮肤没有市场版本号和「检查更新」按钮，但缩略图走的是同一条路径。

**坑**：皮肤中心前端在页面加载时抓一次 catalog 就缓存住，不会因为你改了 `skin.json` 而自动刷新。改完 `skin.json` 后需要重开设置窗口（或重进皮肤页面），让前端重新抓 catalog，缩略图才会出现。后端预览图 URL 返回 200、图片本身正确，但页面仍旧空白——这种「后端对、前端旧」的情况，不是文件没写对。

> 实测环境：Windows + DSH NEXT 桌面端；catalog 与预览图 URL 均 HTTP 200，`preview.light/dark` 字段正确，重开设置窗口后卡片缩略图正常显示。

---

## v22 · 16,241 B / 293 行 —— 🎯 第二个 `span` 里装的是图标时，别再把它当文字藏掉 ✅

2d 那条把「按钮自带的文字标签」藏掉，圆图标里只留图形，选择器是 `span:nth-child(2)`。

**坑**：桌面 App 的「有更新可用」状态会多渲染一个 span —— 而那个 span 里装的是**第二颗图标本身**（`svg`）。`display: none` 于是把图标一起藏了：位置还在、图形没了，看上去就是「↓ 那一格有位置但空白」。同一份 CSS 在 Web GUI 正常，因为 Web GUI 不会有这个状态。

修法：只在 span **里面没有 svg** 时才隐藏。

```css
body:not(:has([data-sidebar-collapsed])) [class*="footArea"] [class*="footerActions"] button:not([class*="cm-footer-stack"] *) > span:nth-child(2):not(:has(svg)) {
  display: none !important;
}
```

这一版同时把前几轮的量测写回就近注释（v17 的 content-box 实测坐标、v19 的让位颗数、连接药丸的真实身份 `ConnectionIndicator`），改代码时不用再翻 CHANGELOG。`skin.json` 的 `version` 也从 `2.0.0` 跟到 **`2.1.0`** —— 本机那份长期停在 `1.0.0`（本地自建时的元数据），没有跟着发布走，这次一并补齐。

> 实测环境：macOS（Intel）+ DSH NEXT 桌面端；Web GUI 1280×800、侧栏 280px 展开。

## v21 · 13,440 B / 254 行 —— 🩹 清掉 36px 空白带 ✅

账号行上方出现一条 36px 的空白（无悬停、无点击、纯空气）。
量出的几何：`footArea` h=145 = `footerActions` **36** + 用量卡 57 + 账号行 52；而按钮本体被绝对定位钉在 y=752。
**绝对定位让按钮脱流，容器却还留在流里占着 36px。**

```css
body:not(:has([data-sidebar-collapsed])) [class*="footArea"] > [class*="footerActions"] {
  height: 0 !important; min-height: 0 !important; max-height: none !important;
  margin: 0 !important; padding: 0 !important; overflow: visible !important;
}
```

坑：三个高度都要写（插件设过 `min-height`）；`overflow` 必须 `visible`，否则把钉住的图标裁掉。

## v20 · 12,877 B / 242 行 —— 📐 让位按实际颗数算 ✅

页脚让位 `padding-right` 原来写死 92px（按「2 颗图标」算的）。只剩 1 颗时多出 42px 空气带，看起来像「有东西被藏了」，其实是**地方空占**。

- 基础 50px（1 颗：6 + 36 + 6 + 2）
- 出现第 2 颗 → 92px（`footerActions button:nth-last-of-type(2)` 及两种包装结构的 `:has()` 变体）
- 3 / 4 / 5 颗 → 134 / 176 / 218px
- 外加 `box-sizing: border-box`：这两个元素是 `content-box`，不加这条 padding 只会把盒子撑大、向右溢出，不会向内让位

**反面教训**：看到「空白占位 + 悬停无轮廓 + 点击无反应」，先量盒子归属，别急着给图标加可见性保险（v17 / v18 两轮都白做）。

## v16–v19 · 仅 macOS 实测 —— 💊 连接药丸压图标

「连接成功」瞬态药丸（`div[role="status"]`，约 2 秒）压在页脚图标上。

| 版本 | 做法 | 结果 |
| :--: | --- | :--: |
| v16 | 给 `triggerRow` 加 `padding-right:46px` | ❌ content-box 只撑大盒子 |
| v17 | 加 `box-sizing:border-box` + 按 CSS Modules 类名隐藏药丸 | ❌ 方向错（药丸本来就不是问题） |
| v18 | 再给 `svg` 加可见性保险 | ❌ 同上 |
| v19 | 让位跟随实际颗数（1 颗 50 / 2 颗 92） | ✅ |

## v15 · 11,709 B / 225 行 —— 🏁 回滚到 v9 + 面板图标条 ✅ 稳定基线

要求是「回到第一次改动之前的那个版本」，随后又指出「底栏对了，但面板那里应该是纯图标的那个版本」。

做法：第 1 段取 v14 的面板图标条，第 2、3 段逐字节取回 v9 —— 靠 `/* ── 1.` `/* ── 2.` `/* ── 3.` 三个段头做 splice。

## v13 / v14 · 7,428 / 7,371 B —— ↕️ footArea 改横向排布 ❌

- v13：`footArea{flex-flow:row wrap}` + 账号行 `flex:1 1 0` + 动作行 `order:2` → 动作行自己折行，图标掉到账号行**下面**
- v14：动作行改 `nowrap`、加 `:has()` 兼容「动作行被多包一层」→ 依旧错

**教训**：`footerActions` 里是 `<div data-slot="sidebar.footer.action" style="display:contents">`，`display:contents` 不生成盒子 → 给这个出口层设 `position:absolute` **完全无效**（v11 挪不动的根因）。

## v11 · 7,687 B —— 🧵 「不数序号」的 flex 横条 ❌

想彻底摆脱序号推断：用 `:has(> button)` 找出「装按钮的那一层」，整层做成右下角 flex 横条。结果按钮被挤小、互相重叠。

## v10 · 11,708 B —— 🎛️ 面板改图标条 + 悬停浮出文字 ✅

官方「侧栏收起」态本来就有 36×36 方块几何（`.collapsed .panelRow{width:36px;height:36px;justify-content:center;padding:0}`），直接搬到展开态用。

文字没丢：`panelTitle` 仍在 DOM，改成绝对定位浮层，`:hover` / `:focus-visible` 时显示 —— **纯 CSS，零脚本，Windows / macOS 都有效**，不依赖 `title` 属性、也不依赖任何插件。

（想「点击折叠并记住状态」才需要一小段前端 JS，且折叠入口本身仍占一行，净收益与图标条相当，所以没做。）

## v9 · 10,207 B —— 🧮 面板单列改自适应多列 ✅

`display:grid` + `repeat(auto-fit,minmax(84px,1fr))`，7 个面板从 4 行变 3 行。

⚠️ **被否的中间版**：曾把字号压到 12.5px、图标 14px 来多换 60px —— 被否决（「牺牲了控件的文字显示效果」）。**此后不再用改字号换空间。**

## v8 · 9,352 B —— 🌱 补齐第 3–5 颗图标的位置 ⚠️

v7 只写了前两颗的位置，第 3 颗会落回 `right:6px` 和电话图标重叠。补了 `:nth-last-of-type(1..5)` + 「各自被包一层」的四层深度兜底。

⚠️ 埋雷：两套判据权重不同、且**没排除 `display:none` 的隐藏按钮**（比如「无更新时」的更新按钮），数量一变序号整体错位 → 图标被排到 `right:132px` 这种奇怪位置。

## v7 · 5,151 B —— 🎯 绝对定位 + 按序号分左右 ✅ 首个可用版

`footArea{position:relative}`，中间层全部 `position:static`，按钮 `position:absolute; right:6px; bottom:6px; 36×36; border-radius:50%`，账号行 `padding-right:92px` 让位。

维护者确认：「这次终于没问题了」。

## v2–v6 —— 🕳️ 为「把图标并进账号行」做的五轮尝试 ❌

| 版本 | 做法 | 死因 |
| :--: | --- | --- |
| v2 | `footArea` 改两列网格，`footerActions` 放窄列 | 窄列塞不下支出卡整块，被挤坏 |
| v3 | `footerActions{display:contents}` 摊平 + `order` 重排 | 图标各自占一整行（`>` 是 DOM 层级，`display:contents` 只改排版不改选择器层级） |
| v4 · 4,693 B | 特异性分层（0,1,0 / 0,3,0 各管一类） | 仍判错元素 |
| v5 · 4,242 B | 改绝对定位 | 两个图标重叠 |
| v6 · 4,236 B | 绝对定位 + 中间层 `position:static` | 仍重叠（两按钮各自被包一层，`first-of-type` 谁都没选中） |

**教训**：不要靠「第 N 个按钮」推断位置 —— 页脚按钮数量是随用户开关插件变化的变量，不是常量。

## v1 · 4,444 B —— 🌱 初版（macOS 移植）

面板两列 + 页脚动作收成一行 + `.ima-rail{min-height:0}`。280×700 实测省约 190px。

---

<div align="center"><sub>🌐 <a href="CHANGELOG.en.md">Read this changelog in English</a>　·　<a href="README.md">返回 README</a></sub></div>
