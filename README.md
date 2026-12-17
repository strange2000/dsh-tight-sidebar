<div align="center">

<h1>🗂️ 紧凑侧边栏 · Tight Sidebar</h1>

<p>
<b>🌐 语言 / Language</b><br>
<a href="README.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E5%BD%93%E5%89%8D-brightgreen?style=for-the-badge" alt="current" height="28"></a> <a href="README.en.md"><img src="https://img.shields.io/badge/English-%E5%88%87%E6%8D%A2%E8%AF%AD%E8%A8%80-2f6feb?style=for-the-badge" alt="switch" height="28"></a><br>
<sub>当前：简体中文　·　Switch to English →</sub></p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3da639?style=flat-square" alt="MIT"></a>
<a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-2.4.6-ff8f2e?style=flat-square" alt="2.4.6"></a>
<a href="#-三段式原理"><img src="https://img.shields.io/badge/pure-CSS-c85cff?style=flat-square" alt="pure CSS"></a>
<a href="#-安装"><img src="https://img.shields.io/badge/platform-DSH%20NEXT%20%C2%B7%20Desktop-2f6feb?style=flat-square" alt="platform"></a>
<a href="CHANGELOG.md"><img src="https://img.shields.io/badge/iterations-38%20(14%20dead%20ends)-8b96a8?style=flat-square" alt="iterations"></a>
</p>

<p><b>给 DeepSeek Harness 用的纯 CSS 侧边栏排版皮肤</b><br>
不改配色、不换材质、不动字体 —— 只把「一行一个」的控件收拢，把纵向空间还给真正要看的「工作区」会话列表。</p>

</div>

> ### 🎯 把侧边栏纵向空间还给「工作区」
>
> **这是这个皮肤最初的动机，也是最终的验收标准。**
>
> 侧栏顶部会不断长出新控件 —— 面板、插件入口、用量卡片、远程控制图标……每多一个，下面那张「工作区」的会话列表就被挤矮一截。
> 这个项目要做的只有一件事：**让「工作区」重新长大**。所有改动都服从这一条，不符合的一律不加。

<table>
<tr>
<td width="50%" valign="top"><img src="docs/assets/before.png" alt="改前：10 个面板各占一行，会话列表被挤到视野外" width="300"><br><sub><b>改前</b> · 10 个面板占满约 740px，会话列表整段被挤出视野</sub></td>
<td width="50%" valign="top"><img src="docs/assets/after.png" alt="改后：面板压成 2 行图标条，同样高度多显示 6 个会话" width="300"><br><sub><b>改后</b> · 面板 = 2 行图标条 66px，同样高度多显示约 6 个会话，图标并入账号行</sub></td>
</tr>
</table>

> 两张图都是真实界面截图，昵称、工作区名、会话标题与用量数字已替换为占位值。

### 🏷 图标没有文字，但不会认不出

面板变成纯图标条之后，最常被问的就是「这不就认不出哪个是哪个了？」——不会。鼠标移到任一图标上，名称立刻从图标下方浮出来，认图标依然是「看图 + 看字」两件事：

<img src="docs/assets/hover-tooltip.png" alt="鼠标悬停 Skill / MCP 图标，下方浮出名称提示" width="440">

- 提示是**纯 CSS** 做的（`:hover` / `:focus-visible`），不依赖任何插件、不依赖 `title` 属性，Windows / macOS / Web 三端表现一致；
- **键盘 `Tab` 聚焦时同样会显示**，不只是鼠标悬停；
- 名称就是面板原本的标题文字，只是被收进浮层 —— 一个字都没删。

---

## ✨ 效果

同一块屏幕，能看到的会话更多：

| 段落 | 做什么 | 省下 |
| --- | --- | :--: |
| 🧱 **全局面板** | 插件 / 记忆 / 任务看板 … 从竖排列表收成 `32×32` 方块横排，**文字不丢**（悬停浮出气泡） | ~110px |
| 📞 **页脚动作** | 远程控制、更新、电话等图标并到账号行右侧，让位随图标颗数自适应 | ~80px |
| 🩹 **遗留空带** | 绝对定位的按钮走了，容器还在流里占 36px → 高度归零 | 36px |
| 📏 **会话轨** | 去掉 `.ima-rail` 的 `min-height:180px`，不再把会话行裁半截 | — |

> 280px 宽、700px 高的侧栏实测：**省出约 190–230px，多显示 6 个以上会话**。

## 📐 三段式原理

皮肤中心是三层结构，这套皮肤**只在最外层动手**：

| 层 | 文件 | 内容 |
| :--: | --- | --- |
| L1 / L2 | `skin.css` | **刻意留空**，只放一个惰性变量 `--dsh-tight-sidebar:1`。不重映射任何 `--dsw-*` 设计令牌 → 配色、圆角、壁纸穿透、字体全部沿用官方 |
| L3 | `patches.css` | 全部改动都在这里（自由选择器层），可写任意 `body:not(:has(...)) ...` 规则 |

所以它**只改排版**：你换主题、换壁纸、改字号，它都不会打架。

所有规则统一带 `body:not(:has([data-sidebar-collapsed]))` 前置 —— **侧栏收起时保持官方布局**，不去猜收起态的形状。

## 🚀 安装

需要 DSH 已装皮肤中心插件 `@linxin666/dsh-client-ui-skin-center`（它提供 `~/.dsh/skins` 目录与 L3 补丁通道）。

> **不想碰命令行？** 直接下发布包 **[dsh-tight-sidebar-v2.4.0.zip](https://github.com/strange2000/dsh-tight-sidebar/releases/latest)**，解压后把里面的 `tight-sidebar` 整个文件夹放进 `~/.dsh/skins/`（Windows 是 `%USERPROFILE%\.dsh\skins\`），文件就位（含 `preview/` 缩略图），然后从第 2️⃣ 步开始。压缩包里另附一份 `安装说明.txt`。

```bash
# 1️⃣ 或者：手动把文件放进用户皮肤目录（含 `preview/` 缩略图）
#    macOS:   ~/.dsh/skins/tight-sidebar/
#    Windows: %USERPROFILE%\.dsh\skins\tight-sidebar\

mkdir -p ~/.dsh/skins/tight-sidebar
mkdir -p ~/.dsh/skins/tight-sidebar/preview
cp skin/skin.json skin/skin.css skin/patches.css ~/.dsh/skins/tight-sidebar/
cp skin/preview/light.jpg skin/preview/dark.jpg ~/.dsh/skins/tight-sidebar/preview/
```

```text
2️⃣ 启用（二选一）
   · 设置 → 皮肤中心 → 紧凑侧边栏 → 使用 / 试穿
   · 或直接写激活文件 ~/.dsh/skin-center-active.json
     {"active":"tight-sidebar","initialized":true}
```

```text
3️⃣ 重开 DSH
   · 桌面端没有页面刷新快捷键 → 彻底退出再打开
   · Web GUI 里 ⌘R / F5 即可
```

**回滚**：皮肤中心切回「官方默认」／把 `skin-center-active.json` 的 `active` 改回 `null`／删掉 `~/.dsh/skins/tight-sidebar/`。

## 🔧 一个具体例子：页脚那 36px

页脚图标被绝对定位钉到账号行右侧后，按钮脱离了文档流 —— 但它的容器还留在流里，保留着 36px 的空盒子。

<img src="docs/assets/footer-compare.png" alt="页脚对比：图标独占一行 → 并入账号行右侧" width="820">

> 左边：动作图标独占一整行，账号行只剩一个头像。右边：图标并入账号行右侧，页脚净省一整行。

**口诀：图标搬家了，旧房子要拆。** 补一条 `height:0` 就够，`overflow` 必须留 `visible`（否则把钉住的图标裁掉）。

## ⚠️ 已知风险

1. 🎯 **靠语义类名，不靠稳定 API。** 选择器匹配 `[class*="panelList"]`、`[class*="footArea"]`、`[class*="settingsArea"]` 这类子串（官方构建会给类名加哈希前缀，如 `bJOniG_footArea`）。宿主升级后若改了这些词，规则**静默失效**：不报错、也不会套错元素，表现就是「皮肤好像没生效」。
2. 📌 **页脚那段是绝对定位方案。** 只要 `footArea` 与 `settingsArea` 在就成立；`footerActions` 在新宿主里**已经不存在**（v2.4.0 实测 0 次命中），所以规则不认容器名，改成数「`footArea` 内、又不在账号行/用量卡里」的按钮来定位（代价见 CHANGELOG 里被推翻的 13 个版本）。
3. 🩹 **`§2f` 的高度归零不可省。** 见上一节，否则页脚永远多一条 36px 空带。
4. 🧪 **只在 DSH NEXT 2.x（Windows / macOS）验证过。** Web GUI 与桌面端共用同一套渲染代码。
5. 🔍 **调样式时别只靠肉眼。** 用浏览器打开 Web GUI（`http://127.0.0.1:<端口>/?token=…`）后，元素盒子的坐标可以直接量出来，比猜 DOM 可靠得多。

## 📜 版本与教训

一共 **38 个编号版本**，其中 **14 个是被推翻的尝试**：网格两列、`display:contents` 摊平、特异性分层、按序号定位、flex 重排、按类名点名包装层、给容器补内边距…… 几乎每条死路都走过。

每个版本为什么失败、教训是什么，全写在 **[CHANGELOG.md](CHANGELOG.md)** —— 那部分比成品更有用。

| 里程碑 | 说明 |
| :--: | --- |
| v1 | macOS 移植初版（面板两列） |
| v7 | 页脚图标首次成功并入账号行 ✅ |
| v15 | 稳定基线：面板图标条 + v7 页脚 ✅ |
| v21 | 让位自适应 + 清掉 36px 空带 ✅ |
| v24 | 适配 `0.2.3-alpha.4` 新增的 38px 包装层 ✅ |
| v31 | 图标回到格子正中、页脚图标贴到侧栏右缘 ✅ |
| v32 | 页脚容器从宿主流失，定位改按真实按钮计数 ✅ |
| v33 | 发布包去备份、文档计数对齐 ✅ |
| v34 | 浅色版预览海报补齐，`light` / `dark` 不再同一张 ✅ |
| v35 | 修 harness 客户端账号行右侧空白，远程图标贴回右缘 ✅ |
| v36 | 页脚图标按结构从右往左排，不再点名任何图标 ⚠️（harness DOM 上图标上下错位、悬浮框压图标） |
| v37 | 图标锚点统一到 footArea + 账号行按图标数让位，修好上下错位与悬浮框 ✅ |
| v38 | 修 hotfix 规则括号（NEXT 失效）+ harness 无浮动图标时右侧空白带 ✅ **当前** |

## 🧩 适配自己的版本

宿主改版或你的屏幕更窄/更宽时，只需要调几个数：

| 想要 | 改哪 |
| --- | --- |
| 面板一行放几个图标 | `panelRow` 的 `width` / `height` / `min-height`（三处必须同改）与 `panelList` 的 `gap` |
| 页脚图标大小与贴边距离 | `§2c` 的 `36px` 与 `§2b/§2e` 的 `6px` |
| 账号行为图标让出多少 | `§2e` 的 50 / 92 / 134 / 176 / 218px 阶梯（每多一颗 +42px） |

容量公式：`n · T + (n − 1) · G ≤ W`（n 个图标、单个 T、间隙 G、可用宽度 W）。

## 🤝 参与改进

动手前先跑一遍自检（零依赖，不用 `npm install`）：

```bash
node scripts/validate-skin.mjs
```

三条硬约束、PR 粒度、提交信息格式、Issue 必填项都在 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 📄 License

[![MIT](https://img.shields.io/badge/license-MIT-3da639?style=flat-square)](LICENSE) · 随便用、随便改，出问题别找我 😄

<div align="center"><sub>🌐 <a href="README.en.md">Read this in English</a></sub></div>
