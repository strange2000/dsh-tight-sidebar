<div align="center">

<h2>📜 Changelog · 变更记录</h2>

<b>🌐 Language / 语言</b>：🇬🇧 <b>English</b>　·　🇨🇳 <a href="CHANGELOG.md"><b>简体中文 →</b></a>

</div>

> A complete record of how this skin got here. ✅ = maintainer-confirmed, ❌ = rejected, ⚠️ = works but hides a trap.
> Version numbers are iteration indices, not releases — **the first release is `2.0.0`** (= v21), `2.1.0` = v22, `2.2.0` = v23, `2.3.0` = v31, `2.4.0` = v32, `2.4.1` = v33, `2.4.2` = v34, `2.4.3` = v35, `2.4.4` = v36, `2.4.5` = v37, `2.4.6` = v38.

---

## v38 · 35,513 B / 574 lines · `2.4.6` — 🩹 Fixed the hotfix selector bracket and the blank band on harness without floating icons ✅

After v2.4.5 the user measured two issues: (1) the tight sidebar stopped working entirely on DSH NEXT; (2) a blank band reappeared at the far right of the footer on the deepseek harness client.

- **Why it broke (my typo)**: the 11 guard rules added after v2.4.5 were missing one closing bracket in the selector end (`:not(... *))` should be `*)))`); the browser discards the whole rule, so the hotfix never applied on DSH NEXT. Fixed — all three `patches.css` copies hash-identical (`732145b1…`), all 62 rule blocks balanced.
- **Blank-band root cause**: v2.4.4/2.4.5 assumed the first slot right of the account row is a floating icon, pinning the account button to `right:48px` and `triggerRow padding-right:92px`. Harness's `footerActions` is an empty shell (usage card only, no floating icon) → nobody occupies that slot, leaving a 48px band.
- **Fix (guard, only when no floating icon, no icon named)**: only when `footArea` has no floating-icon button, place the account-row buttons at `right:6/48/90/…px` by count and yield `triggerRow padding-right` 48/90/132/…px; DSH NEXT with floating icons keeps the v2.4.4/2.4.5 behaviour, fully untouched. Measured on harness (1 icon): icon x230..266 (6px from right), account button 154→198px, 22px gap to the icon, band gone.
- **Unchanged**: the rest of the CSS, preview images, README/CONTRIBUTING structure; version `2.4.5` → `2.4.6`; badges/counters → `2.4.6` / `38 (14 dead ends)`; this table gains `2.4.6` = v38 (the bracket typo is a pre-release self-check, not a new dead end).

## v37 · 31,337 B / 552 lines · `2.4.5` — 🎯 All footer icons anchored to footArea; fixes misaligned icons and the hover box ✅

v2.4.4's structural count-and-position approach exposed two new problems on DSH NEXT's harness DOM (sidebar build `OpoS0a_`): the remote icon in the account row is anchored to its own `triggerRow` while the one in `footerActions` is anchored to `footArea`; both write `bottom:6px` but against different containers, leaving a 4px difference — one icon sits higher. The account menu button is `width:246px`, full row, so the hover grey box covers the icons on the right. User reported "footer icons misaligned vertically + hover box covering icons".

- **Measured root cause**: `triggerRow` carries `position:relative`. The account-row Remote icon is at y=748, the `footerActions` remote-control at y=752 — same `bottom:6px`, different containing blocks → 4px gap. The 246px account button → hover box over the icons.
- **Fix (still no icon names)**: `triggerRow` becomes `position:static` → every footer icon anchors to `footArea`, same right edge and same y; `triggerRow` reserves `padding-right` by icon count: 92px for the base 2 slots; the 3rd/4th/5th are shifted left by 42px automatically via `:has(footerActions button:nth-last-of-type(3..5))` → 134/176/218px. Any count, auto-yield.
- **Measured** (Web GUI boxes): the two icons sit at x=188 / x=230, both y=752 — perfectly level; the account button shrank 246→154px with a 24px gap to the icons; the hover box wraps only the avatar + nickname, no longer covering the icons.
- Version `2.4.4` → `2.4.5`; README / README.en badges → `2.4.5` / `37 (14 dead ends)`, prose counter aligned with the badge (previously prose said 35/13 while badge said 36/14); both CONTRIBUTING files "36 iterations" → "37"; this mapping table gains `2.4.5` = v37. v2.4.4's structural approach is inherited, so no new dead end is counted.

---

## v36 · 28,943 B / 517 lines · `2.4.4` — 🎯 Footer icons line up right-to-left by structure, no icon ever named ✅

Reverts v2.4.3's `2k-harness` (`:has([class*="RemoteAccountEntry"])` + `padding-right:6px`) — that icon-name-specific rule pushed the in-flow remote icon to x≈240 on DSH NEXT, colliding with the 2j floating icon (x≈230…266). The user was explicit: "don't pin any icon, so a third one added later still lines up automatically; I want them arranged right-to-left."

- **Measured root cause**: the NEXT harness account row `triggerRow` holds two remote entries — one is the phone icon that 2j floats to `right:6px`, the other is the in-flow `dshRemoteAccountEntry` (desktop icon). v2.4.3 shrank the latter's `settingsArea` padding to 6px, pushing it into the exact same corner.
- **Fix (zero icon names, pure structure)**: every button inside a child of the account row *after* the account menu (`:first-child`) is absolutely positioned to the footArea's right edge, 36×36 circle, stepping 42px right-to-left (36 icon + 6 gap); the 2nd–5th use `:nth-last-child(2..5):not(:first-child) button` at `right:90/132/174/216px`. `:not(:first-child)` guarantees the account menu is never treated as an icon. Any count, auto-spaced — adding a third icon needs no CSS change.
- **Measured** (1280×800, 280px sidebar, Web GUI boxes): desktop icon x182…218, phone icon x230…266, 12px gap with no overlap, both to the right of the account name, right-to-left phone→desktop.
- Version `2.4.3` → `2.4.4`; README / README.en badges and counters → `2.4.4` / `36 (14 dead ends)`; both CONTRIBUTING files "35 iterations" → "36"; this mapping table gains `2.4.4` = v36.

---

## v35 · 27,689 B / 496 lines · `2.4.3` — 🩹 Fixed the blank gap at the right of the account row on the harness client ✅

Only one CSS rule added (11 lines, +797 B). The previous `2k` reserved space with a hard-coded `padding-right:48px` for the old DOM, but the new harness client puts the remote entry `dshRemoteAccountEntry` **inside** `settingsArea` in normal flow — not an absolute-positioned sibling as before — so that padding just turned into a blank band to the right of the icon.

- **Measured** in the Web GUI: the account area ends at x=272; with `padding-right:48px` the remote icon stops at x=224, leaving 48px blank (the host's default 92px leaves 92px; raising it to 90px only pushes the icon further left). The existing `2j` rule meant to float the icon to the bottom-right never matched here: its `:not([class*="settingsArea"] *)` excludes a button that lives *inside* the account area.
- **Fix**: `footArea:has([class*="RemoteAccountEntry"]) settingsArea { padding-right:6px }` — the icon is already in flow and needs no reservation, so shrinking the padding puts it back against the right edge (icon at 240…266, 6px margin). The old DOM does not match `:has(RemoteAccountEntry)` and keeps the original 48px / 90px ladder; the two branches cannot collide.
- Version `2.4.2` → `2.4.3`; README / README.en badges and counters → `2.4.3` / `35 (13 dead ends)`; both CONTRIBUTING files "34 iterations" → "35"; this mapping table gains `2.4.3` = v35.

---

## v34 · 26,892 B / 484 lines · `2.4.2` — 🖼 A light-theme preview poster, so `light` and `dark` are no longer one file ✅

Not a byte of CSS changed (identical to v32 / v33: 26,892 B / SHA `c3933ea4…b815be07`). Only the preview image and the docs moved:

- `skin/preview/light.jpg` is now a **light-background** poster (1280×640, 88,632 B, SHA `c246efa3…`): same layout as the dark one — copy block on the left (title / subtitle / three space-saving points / the 纯 CSS · zero-dependency · MIT chips / repo URL), and on the right the "改前 10 panels, one per row" card and the "改后 2 icon rows, 66px" card with an arrow between them. The palette flips to a pale blue-grey gradient with white cards; the three bullet dots keep their blue / orange / green coding.
- `skin/preview/dark.jpg` is untouched (the dark-background one, 95,815 B / SHA `9bba260a…`). The two files now differ.
- The poster source lives in the repo: `docs/poster-light.html` (13,219 B, plain HTML/CSS + inline SVG icons, no external dependencies). To regenerate:
  `chrome --headless=new --screenshot=light.png --window-size=1280,640 --force-device-scale-factor=1 file:///…/docs/poster-light.html`, then convert to JPG at quality 88.
- Version `2.4.1` → `2.4.2`; README / README.en badges and counters → `2.4.2` / `34 (13 dead ends)`; both CONTRIBUTING files "33 iterations" → "34"; this mapping table gains `2.4.2` = v34.
- **Correction to v33**: both images were **dark-background** posters all along — the missing one was the **light** version, not "a dark screenshot". That v33 line now carries a note.

---

## v33 · 26,892 B / 484 lines · `2.4.1` — 🧹 Packaging and doc counters only; not a single byte of CSS changed ✅

This version does not touch styling: `skin/patches.css` is **byte-identical** to v32 (26,892 B / SHA `c3933ea4…b815be07`). Everything changed is about what gets shipped:

- The release zip had picked up `patches.css.v2.3.0.bak` (a 24,463 B backup) — packing now only takes the real files under `skin/`, backups stay out.
- The README / README.en badges were still on `2.2.0` / `23 (10 dead ends)`, the prose said "31 numbered iterations", and the milestone table still marked v31 as "current" — all aligned to `2.4.1` / `33 (13 dead ends)` / v33.
- The README claimed the footer needed `footArea / footerActions / settingsArea` to exist together, contradicting v32's finding (`footerActions` is 0 hits) — now reads "`footArea` + `settingsArea`; `footerActions` may be absent".
- Both CONTRIBUTING files went from "21 iterations / ten dead ends" to "33 iterations / thirteen dead ends".

⚠️ Known, not fixed: `preview/light.jpg` and `preview/dark.jpg` were the same image at that point (identical SHA).

> **Correction (2026-12-14, v34)**: both were **dark-background** posters; what was missing was the **light** version, not "a dark screenshot". v34 added the light one and the two files now have different SHAs.

---

## v32 · 26,892 B / 484 lines · `2.4.0` — 🎯 The footer container is gone, and every rule that targeted it went with it ✅

Symptom: the two account-row icons sat against the account name, ~48px short of the sidebar's right edge, leaving a reserved but empty band.

Not a missing stylesheet — the **selector's premise had disappeared**. Every v2.3.0 footer rule (the 2b/2c `right:-40 / 2 / 44 / 86` ladder) hung off `[class*=footerActions]`, and in DSH NEXT `2.0.25-next` that container **does not exist at all** (element boxes read straight from the running GUI: `footArea` is there, `footerActions` is not). Not one rung applied, so the icons stayed wherever the plugins put them. Second cause: `settingsArea` reserved a hard-coded 92px (sized for two icons) while only one floated, squeezing the account row to 172px and stranding the in-row icon at 180.

Fix (two rules): **2j** stops naming the container — buttons inside `footArea` but outside the account row / usage card are pinned with `position:absolute; right:6px; bottom:6px`; when a second one appears, `:has()` shifts the first left by 42px (counting buttons, not ordering them). **2k** reserves by actual icon count (48px for one, 90px for two).

Measured (280px sidebar, content edge 272): 📱 192…228 → **230…266** (6px from the edge); 🖥 154…180 → 198…224; gap 12 → **6**; dead band 44px → **6px**.

---

## v26–v31 · 24,463 B / 446 lines · `2.3.0` — 🎯 The icons were never "left-shifted" by the container; they were not centred ✅

Three symptoms, pushed back three times by the user, and it only settled once the element boxes were read **straight out of the running GUI in a browser**:

1. The whole strip of panel icons sat left of the "Workspace" heading;
2. "More" (the grid-plus tile) sat about 20px right of the other icons in its row;
3. The two round footer icons overlapped the account name.

**The chain of wrong turns (worth recording)**

| Round | What was tried | Result |
| :--: | --- | --- |
| v25 | Point at the `panelEntry` / `moreAnchor` class names | Aligned in the Web GUI, "More" still 20px off in the desktop app |
| v26 | Flatten two levels of wrappers with a wildcard + add `padding-left:10px` to `panelList` | **Changed nothing visible** |
| — | Measure with `CopyFromScreen` / `PrintWindow` window grabs | Never captured Electron's self-drawn footer, produced a false "the footer disappeared" report |

**Real cause**: the v26 "flatten the inner level" rule was `[class*="panelList"] > * > *:not(button)` — but a `panelEntry`'s direct children are not just the `button`; `panelGlyph` and `panelTitle` are two `span`s as well. The rule forced the icon itself to `position:static` + 32×32, which destroyed its centring: `panelEntry` was already at x=18 while `panelGlyph` got dragged back to x=8. **So any amount of padding on the outside was pointless — the icon was never inside the tile.**

**Fix**

```css
/* Flatten only the panelEntry level; touch nothing inside it (v27 removed the harmful inner rule) */
body:not(:has([data-sidebar-collapsed])) [class*="panelList"] > * { /* 32×32, no border-inline */ }

/* The icon itself: absolute + zero insets + auto margins forces it back to the tile centre */
body:not(:has([data-sidebar-collapsed])) [class*="panelList"] [class*="panelGlyph"] {
  position: absolute !important; inset: 0 !important; margin: auto !important;
  width: 16px !important; height: 16px !important;
}
```

Once the icon sits in the centre of its 32px tile, the first column's left edge lands at **18.3**, while the "Workspace" heading and its folder icon measure **19** — aligned by construction. **`panelList` needs no `padding` at all** (v29's 5px and v30's 0 were both just undoing v26's 10px).

"More" is a different structure; `> *:has(> button[aria-haspopup="menu"])` pins both the shell and its inner button to 32×32.

**Footer**: the absolutely-positioned containing block's right edge is 46px short of `footArea`'s right edge (root cause undiagnosed, possibly another layer with right padding). Rather than guess, all five `right` values were shifted by −46: `6→-40`, `48→2`, `90→44`, `132→86`, `174→128`. The monitor icon's right edge went from 225.7 to **270** against a sidebar right edge of 272 — flush.

**The extra pin button that appears on hover**: upstream `SidebarRoot.tsx:96` reads `{wide && canUnpin && …}` — it is only rendered in the wide (labelled) layout. This icon strip emulates the collapsed layout, so keeping it would mean a second clickable target on top of a 32px tile, which always covers the icon. It is hidden; unpinning still works from the "More" menu.

> Two lessons. ① **Electron window screenshots are not trustworthy**: `CopyFromScreen` and `PrintWindow` (all three flags) both returned a blank footer for a window where the user could plainly see the icons — treating "I didn't capture it" as "it isn't there" cost a whole round. ② **The right move is to open the Web GUI in a browser and measure**: desktop and Web GUI share the same rendering code, and `browser_screenshot` plus DOM boxes give coordinates accurate to a decimal place, better than eyes or pixel scans.

> Tested on Windows with DSH NEXT Desktop (`0.2.3-alpha.4`); Web GUI 1280×800, sidebar 280px expanded.

## v24–v25 · 321 lines — 🔩 `0.2.3-alpha.4` ships an extra 38px wrapper ✅

After the host upgrade, a `.panelEntry` wrapper appeared between `panelList` and `panelRow`, and upstream gives it `border-inline: 3px` — measured **38px** wide while the icon is 32px. The selected background and hover highlight are painted on that layer, so it looks like "the background block is a ring fatter than the icon".

v24 pins the wrapper to 32px and removes the 3px border so the background and the icon coincide. v25 further targets the `panelEntry` / `moreAnchor` class names — aligned in the Web GUI, but "More" stayed 20px off in the desktop app, which led to the wildcard approach in v26 (see above).

## v23 · 2.2.0 — 🖼️ Thumbnail added to the skin card ✅

Before this, the locally installed skin showed an empty card in the skin center: name and description were there, but the thumbnail area was blank.

The fix has two parts:

- Add a `preview` field to `skin/skin.json`, pointing at `preview/light.jpg` / `preview/dark.jpg`;
- Add `skin/preview/` with a before/after comparison image (shared by both themes; the skin center picks the right one from the current theme).

The skin-center backend writes this field into the catalog (`/api/skin-center/v2/catalog`), and the front end renders `<img src="…/skins/tight-sidebar/preview/light.jpg">` on the card. Local skins have no marketplace version or update button, but their thumbnails go through the same path.

**Trap**: the skin-center front end fetches the catalog once on page load and caches it; editing `skin.json` alone won't refresh it. You need to reopen the settings window (or re-enter the skin page) so the front end refetches the catalog and the thumbnail appears. The preview URL returning 200 with a correct image while the card stays blank is a "backend right, front end stale" case — not a file problem.

> Tested on Windows with DSH NEXT Desktop; catalog and preview URLs both HTTP 200, `preview.light/dark` fields correct, thumbnail shows after reopening the settings window.

---

## v22 · 16,241 B / 293 lines — 🎯 When the second `span` holds an icon, stop treating it as a text label ✅

Rule 2d hides a button's own text label so the round icon shows only its glyph; its selector is `span:nth-child(2)`.

**Trap**: in the desktop app's "update available" state the button renders one extra span — and that span contains **the second icon itself** (`svg`). `display: none` took the icon with it: the slot stayed, the glyph vanished, which reads as "the ↓ cell is there but empty". The same CSS is fine in the Web GUI, which never enters that state.

Fix: only hide the span when it contains **no** svg.

```css
body:not(:has([data-sidebar-collapsed])) [class*="footArea"] [class*="footerActions"] button:not([class*="cm-footer-stack"] *) > span:nth-child(2):not(:has(svg)) {
  display: none !important;
}
```

This release also moves the earlier measurements into inline comments (v17's content-box coordinates, v19's per-icon-count reservation, the real identity of the connection pill — `ConnectionIndicator`), so you no longer have to open the changelog while editing CSS. `skin.json`'s `version` follows along, `2.0.0` → **`2.1.0`** — the local copy had been stuck at `1.0.0` (metadata from when it was a private skin) and never tracked a release.

> Tested on macOS (Intel) with DSH NEXT desktop; Web GUI 1280×800, sidebar expanded at 280px.

## v21 · 13,440 B / 254 lines — 🩹 Removing the 36px empty band ✅

A 36px block of nothing appeared above the account row (no hover, no click, just air).
Measured geometry: `footArea` h=145 = `footerActions` **36** + usage card 57 + account row 52, while the buttons themselves sit at y=752 — pinned by absolute positioning.

**Absolute positioning takes the buttons out of flow, but the container stays in flow holding 36px.**

```css
body:not(:has([data-sidebar-collapsed])) [class*="footArea"] > [class*="footerActions"] {
  height: 0 !important; min-height: 0 !important; max-height: none !important;
  margin: 0 !important; padding: 0 !important; overflow: visible !important;
}
```

Traps: all three heights are needed (plugins set `min-height`); `overflow` must stay `visible` or the pinned icons get clipped.

## v20 · 12,877 B / 242 lines — 📐 Reserving space by actual icon count ✅

The footer's `padding-right` was hard-coded to 92px (calculated for 2 icons). With a single icon it left a 42px air gap that looked like *something was hidden* — it was simply unused space.

- Base 50px (1 icon: 6 + 36 + 6 + 2)
- 2nd icon appears → 92px (`footerActions button:nth-last-of-type(2)` plus `:has()` variants for two wrapper structures)
- 3 / 4 / 5 icons → 134 / 176 / 218px
- Plus `box-sizing: border-box`: these elements are `content-box`, so padding alone only grows the box and overflows to the right

**Lesson (learned the hard way)**: on "empty space + no hover outline + no click reaction", measure which box owns the space — don't rush to add visibility safety nets for the icons (v17 / v18 were both wasted).

## v16–v19 · macOS only — 💊 The "connected" pill overlapping icons

The transient "connected" pill (`div[role="status"]`, ~2s) sat on top of the footer icons.

| Version | Approach | Result |
| :--: | --- | :--: |
| v16 | `padding-right:46px` on `triggerRow` | ❌ content-box just grows the box |
| v17 | `box-sizing:border-box` + hide the pill by CSS-Modules class | ❌ wrong direction (the pill was never the problem) |
| v18 | plus a visibility safety net on `svg` | ❌ same |
| v19 | reserve space by actual count (50 / 92) | ✅ |

## v15 · 11,709 B / 225 lines — 🏁 Roll back to v9 + panel icon bar ✅ stable baseline

The request was "go back to the version before the first change", followed by "the footer is right now, but the panel area should be the icon-only version".

Method: section 1 from v14's icon bar, sections 2 and 3 taken byte-for-byte from v9 — spliced using the `/* ── 1.` `/* ── 2.` `/* ── 3.` section headers.

## v13 / v14 · 7,428 / 7,371 B — ↕️ Reworking `footArea` into a horizontal row ❌

- v13: `footArea{flex-flow:row wrap}` + account row `flex:1 1 0` + action row `order:2` → the action row wrapped onto its own line and dropped **below** the account row
- v14: action row `nowrap` plus `:has()` support for a doubly-wrapped row → still wrong

**Lesson**: inside `footerActions` there is `<div data-slot="sidebar.footer.action" style="display:contents">`. `display:contents` generates no box, so `position:absolute` on that outlet **does nothing** — the root cause of v11 not moving.

## v11 · 7,687 B — 🧵 A "no index counting" flex strip ❌

An attempt to drop index-based reasoning entirely: find "the layer that holds the buttons" with `:has(> button)` and turn that layer into a bottom-right flex strip. Result: buttons shrank and overlapped.

## v10 · 11,708 B — 🎛️ Panel icon bar with hover tooltips ✅

The official *collapsed rail* already has 36×36 tile geometry (`.collapsed .panelRow{width:36px;height:36px;justify-content:center;padding:0}`) — reused as-is in the expanded state.

Text is not lost: `panelTitle` stays in the DOM and becomes an absolutely-positioned tooltip revealed on `:hover` / `:focus-visible`. **Pure CSS, zero JavaScript, works on both Windows and macOS**, no `title` attribute, no plugin dependency.

(A click-to-collapse-with-persisted-state would need a small renderer-side script, and the collapse entry itself still occupies a row — net gain equals the icon bar, so it was not done.)

## v9 · 10,207 B — 🧮 Panel list: single column → responsive multi-column ✅

`display:grid` + `repeat(auto-fit,minmax(84px,1fr))`: 7 panels went from 4 rows to 3.

⚠️ **Rejected intermediate version**: shrinking the font to 12.5px and icons to 14px to reclaim another 60px was turned down ("it sacrifices text legibility of the controls"). **No more space trades via font size.**

## v8 · 9,352 B — 🌱 Positioning for a possible 3rd–5th icon ⚠️

v7 only positioned the first two icons; a 3rd would fall back to `right:6px` and overlap the phone icon. Added `:nth-last-of-type(1..5)` plus four depth levels of "each button wrapped separately" fallbacks.

⚠️ Trap: the two rule sets had different specificity and **did not exclude `display:none` hidden buttons** (e.g. the update button when no update exists). Once the count changed, indices shifted and an icon landed at `right:132px`.

## v7 · 5,151 B — 🎯 Absolute positioning + index-based left/right ✅ first working version

`footArea{position:relative}`, every intermediate layer `position:static`, buttons `position:absolute; right:6px; bottom:6px; 36×36; border-radius:50%`, account row `padding-right:92px`.

Maintainer: "this time it's finally fine."

## v2–v6 — 🕳️ Five attempts at merging icons into the account row ❌

| Version | Approach | Cause of death |
| :--: | --- | --- |
| v2 | `footArea` as a two-column grid, `footerActions` in the narrow column | the cost card could not fit the narrow column and got crushed |
| v3 | `footerActions{display:contents}` flattening + `order` reshuffling | each icon took a full row (`>` is DOM hierarchy; `display:contents` only changes layout) |
| v4 · 4,693 B | specificity tiers (0,1,0 / 0,3,0) | still matched the wrong elements |
| v5 · 4,242 B | absolute positioning | the two icons overlapped |
| v6 · 4,236 B | absolute positioning + `position:static` on intermediate layers | still overlapped (`first-of-type` matched nothing when each button has its own wrapper) |

**Lesson**: never infer position from "the Nth button" — the number of footer buttons is a variable driven by which plugins the user enables.

## v1 · 4,444 B — 🌱 Initial version (macOS port)

Two-column panels + footer actions on one row + `.ima-rail{min-height:0}`. ~190px saved at 280×700.

---

<div align="center"><sub>🇨🇳 <a href="CHANGELOG.md">用中文阅读本变更记录</a>　·　<a href="README.en.md">Back to README</a></sub></div>
