# 全能本地音频播放器

一个**单文件、纯前端、完全离线**的音频播放器。导入本地音频即可播放，常见格式走浏览器原生解码，冷门格式（WMA / APE / ALAC / AMR 等）由内嵌的 ffmpeg.wasm 自动转码后播放。

不需要服务端、不需要构建、不联网、不上传任何文件。

---

## 界面预览

桌面横屏为两列布局，窄屏自动回退为单列：

```
┌──────────────────────────────────────────────────────────────┐
│  ┌──────────────────────┐   ┌─────────────────────────────┐  │
│  │                      │   │  文件名 / 状态                │  │
│  │    内嵌星轨壁纸       │   │  ━━━━━━━●───────  进度条      │  │
│  │    (播放时缓慢推拉)    │   │  0:00              3:24      │  │
│  │                      │   │  [音量] ━━━━━●────  音量条     │  │
│  │              [刷新]   │   │                              │  │
│  │    ▁▃▅▇▅▃  声波       │   │  重放    播放    停止          │  │
│  └──────────────────────┘   │  [ 导入本地音频文件 ]          │  │
│                             └─────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

> 图标均为内联 SVG，无 emoji、无图标字体、无外部资源。下表中的符号仅用于标注界面对应的图标语义。

---

## 特性

- **本地导入**：通过 `URL.createObjectURL` 在浏览器内读取文件，文件不会离开你的电脑
- **两级解码**：原生可解的格式秒开；原生失败或超时自动触发 ffmpeg.wasm 转码为 WAV 再播
- **加载进度**：加载期间显示缓冲百分比与加载/转码进度条，**加载完成才能播放**
- **完整控制**：播放 / 暂停 / 停止 / 重放 / 进度跳转（点击 + 拖拽 + 触摸）/ 音量
- **离线壁纸**：星轨壁纸以 Base64 内嵌，播放时带 Ken Burns 缓慢推拉动效，无图源 API
- **响应式布局**：手机竖屏单列、桌面横屏两列、矮横屏紧凑两列，逐级适配到超宽屏
- **动效体系**：入场错峰淡入、声波律动、播放键涟漪与脉冲环、图标弹性形变、状态文字淡入；遵循系统「减少动态效果」设置
- **键盘操作**与 `:focus-visible` 焦点环，进度条 / 音量条带 `role="slider"` 与 ARIA 值
- **零依赖**：无 CDN、无 npm、无构建步骤、无网络请求

---

## 快速开始

### 方式一：直接打开（最简单）

双击 `audio-player.html`，用现代浏览器打开即可。

```bash
# macOS
open audio-player.html
# Linux
xdg-open audio-player.html
# Windows
start audio-player.html
```

### 方式二：本地静态服务器（推荐）

静态服务器能避免 `file://` 协议下个别浏览器的限制，也是仓库开发与调试时推荐的方式：

```bash
# Python 3
python3 -m http.server 8080

# 或者 Node.js
npx serve .
```

然后访问 `http://localhost:8080/audio-player.html`。

> 这只是分发静态文件，**不是业务服务端**，解码与播放依然全部在浏览器内完成。

### 使用步骤

1. 点击「导入本地音频文件」，选择音频
2. 等待状态变为「加载完成，可播放」（冷门格式会先显示转码进度）
3. 点击大播放键，或用空格键开始播放

---

## 支持的格式

| 类别 | 格式 | 处理方式 |
| --- | --- | --- |
| 浏览器原生 | MP3、WAV、FLAC、M4A / AAC、OGG、Opus 等 | 直接播放 |
| 转码兜底 | WMA、APE、ALAC、AMR、AC3、DTS、WavPack、TTA、MPC、TAK 等 | 内嵌 ffmpeg.wasm 转 WAV 后播放 |

文件选择框的 `accept` 已补齐常见与冷门扩展名，避免有效文件被过滤成不可选。格式识别读取文件头 magic bytes（不依赖扩展名 / MIME），错误信息会区分「编码不支持」「文件损坏」「无法识别」等情况。

**说明**：ffmpeg.wasm 解码器（`@ffmpeg/ffmpeg` 0.12.10 通信协议 + `@ffmpeg/core` 0.12.6 单线程版）及其 worker 已以 Base64 内嵌，运行时还原为 Blob URL，因此首次转码需要一点初始化时间，但**不需要下载任何东西**。

---

## 操作说明

### 控制按钮

| 按钮 | 作用 |
| --- | --- |
| ⏮ 重放 | 回到开头并立即播放 |
| ▶ / ⏸ 播放 / 暂停 | 大尺寸触摸友好的主按钮，随时切换 |
| ⏹ 停止 | 随时停止并归零进度 |
| 进度条 | 点击、按住拖拽、触摸滑动跳转 |
| 音量条 | 点击或拖拽调节 |
| 壁纸右上角刷新键 | 重新应用内嵌壁纸（无换图功能） |

### 键盘快捷键

| 按键 | 作用 |
| --- | --- |
| `Space` | 播放 / 暂停 |
| `S` | 停止 |
| `R` | 重放 |
| `←` / `→` | 快退 / 快进 5 秒 |

焦点位于输入框或可编辑区域时快捷键不会触发。

---

## 响应式断点

| 条件 | 布局 |
| --- | --- |
| `≤359px` | 超窄屏单列，缩小内边距与控件 |
| `360–479px` | 手机单列 |
| `480–899px` | 平板竖屏 / 中等窗口，单列加宽至 560px |
| `≥900px` 且横屏 | 左壁纸 + 右控制台两列 |
| `≥1280px` / `≥1600px` | 逐级放大，最大限宽 1320px |
| 高度 `≤600px` 且横屏、`≥640px` | 矮横屏紧凑两列，允许滚动 |
| `prefers-reduced-motion: reduce` | 关闭全部动画 |

尺寸使用 `clamp()` 与 CSS 变量驱动，hover 反馈仅在精确指针设备启用。

---

## 实现要点

- **音频源**：`<audio>` + `URL.createObjectURL(File)`，切换文件时 `pause()`、撤销旧 URL、重置进度，页面卸载时统一释放
- **就绪判定**：`canplay` 解锁播放，`canplaythrough` 仅补满缓冲条；`duration` 为 `Infinity` / `0` / `NaN` 时跳过百分比计算
- **失败兜底**：原生 `error` 或 5 秒超时自动转码；转码结果用**世代令牌**校验，防止快速切换文件时旧异步结果覆盖新文件
- **异常防护**：`audio.play()` 统一捕获 Promise 异常，避免快速操作触发 `AbortError` / `NotAllowedError`
- **壁纸**：单张 Base64 图 + `background-size: cover` + 渐变压暗，播放态通过 `animation-play-state` 控制推拉暂停/恢复
- **图标**：全部内联 `<svg>` 手绘路径，无 emoji、无字体图标、无图形库

---

## 自定义

全部代码集中在 `audio-player.html` 一个文件内，直接改即可：

| 想改什么 | 改哪里 |
| --- | --- |
| 壁纸 | 替换 `EMBED_WALLPAPER` 常量为新的 `data:image/...;base64,...` |
| 主题配色 / 圆角 / 按钮尺寸 | `<style>` 顶部的 `:root` CSS 变量 |
| 动效时长与曲线 | `--ease` / `--spring` 及各 `@keyframes` |
| 快捷键 | 底部 `keydown` 监听 |
| 支持的扩展名 | `<input type="file">` 的 `accept` 属性 |
| 转码参数 | `transcodeToPlayable()` 中的 ffmpeg 命令（当前为 44.1kHz / 双声道 / WAV） |

**想给文件瘦身**：当前约 42MB，主要是内嵌的 ffmpeg 解码器与 Base64 壁纸。如果只在常见格式下使用，可以移除内嵌解码器相关代码块并删除 `fallbackTranscode()` 调用，文件会降到几百 KB，代价是失去冷门格式支持。

---

## 已知限制

- **文件体积约 42MB**：这是「完全离线 + 全格式」的代价，首次打开时浏览器需要解析内嵌的 Base64 解码器
- **首次转码稍慢**：解码器初始化在浏览器内完成，大文件转码耗时与设备性能相关
- **不是 100% 万能**：带 DRM、已损坏、或 ffmpeg 本身无法解析的文件仍会失败，此时会给出明确错误提示
- **浏览器要求**：需要支持 WebAssembly、Blob URL、`URL.createObjectURL` 的现代浏览器（Chromium / Firefox / Safari 近期版本）
- 代码里 `__fetchFile()` 保留了对字符串输入的 `fetch` 分支（沿用官方工具函数写法），实际调用传入的是 `File`，因此运行期不发起网络请求

---

## 常见问题

**Q：为什么播放键一直是灰的？**
加载完成前按钮保持禁用，这是设计如此。等待状态变为「加载完成，可播放」；若长时间不动，检查控制台报错或换一个文件重试。

**Q：提示「该文件无法播放，可能已损坏」？**
原生解码与内嵌转码都已尝试失败。可以先用 ffmpeg / 格式工厂转成 MP3 再导入。

**Q：为什么没有在线壁纸 / 换图功能？**
图源 API 已全部移除，壁纸彻底离线。想换图直接替换 `EMBED_WALLPAPER` 常量。

**Q：可以部署到 GitHub Pages 吗？**
可以，它就是个静态 HTML 文件。但 42MB 体积会拖慢首屏加载，建议按上面的「瘦身」说明裁剪后再部署。

---

## 项目结构

```
.
├── audio-player.html   # 播放器本体（单文件，含全部 CSS / JS / 壁纸 / 解码器）
└── README.md           # 本文档
```

---

## 许可证

本项目使用MIT-NC许可证
MIT + No Capture License (MITNC-1.1)
SPDX-License-Identifier: LicenseRef-MITNC-1.1
Source-Available License (Not OSI Open Source)

Copyright (c) 2026-2027 果园

Subject to the exclusions and conditions below (including Section 2(e)),
permission is hereby granted, free of charge, to any person or entity
other than an Excluded Party obtaining a copy of this software, source
code, research, prose, documentation, benchmarks, datasets, weights,
configurations, and associated files (the "Work"), to use, copy, modify,
merge, publish, distribute, sublicense, and/or sell the Work.

1. NOTICE, CMI, AND FLOW-DOWN. Every copy or substantial portion of the
Work must keep the above copyright notice, this entire license (including
Sections 1 and 2), the SPDX identifier, and any attribution or
rights-management identifier the author links to this license. Where
protected as copyright management information (17 U.S.C. § 1202(c)) or
electronic rights-management information, none of it may be removed or
altered in copying, scraping, ingestion, or distribution. "Covered
Artifact" means the Work, any substantial portion or direct modification
of it, and any dataset, synthetic training corpus, benchmark, or
fine-tuned weights incorporating or derived from it (not independent
third-party material or unrelated end-user apps in ordinary commerce).
Redistributed or sublicensed Covered Artifacts remain subject to this
license. Grants under this license to Excluded Parties are void.

2. NO CAPTURE EXCLUSION AND RESERVATION OF RIGHTS. This Section limits the
grant. All text and data mining rights are expressly reserved (including
EU Directive 2019/790 Art. 4(3) and equivalent laws worldwide) and
licensed only to non-Excluded parties, except as non-waivable law
requires. No copyright, patent, database, or other right is granted to an
Excluded Party, absent written terms with the copyright holder.
(a) Excluded Party. Any public or private entity whose Controlled Group
trains, post-trains, or commissions a general-purpose or foundation AI
model on publicly available third-party works (directly or via base models
or synthetic data) and, for that model, its family, or successors:
(i) Asymmetric Research Restriction: offers a public model that blocks or
materially degrades lawful scientific, software, defensive security, or
AI/ML research (including pretraining, architecture, tokenizer, optimizer,
or scaling) by policy, classifier, or capability cap, while keeping an
internal or privileged model free of that restriction or cap; or
(ii) Asymmetric VIP Gating: externally offers or deploys a general-purpose
frontier model or capability tier to an invitation-only, discretionarily
vetted, government-selected, or exclusive partner group, but withholds
substantially equivalent capabilities from the public on practically
obtainable, non-discriminatory published terms ("Public Terms").
"Controlled Group" means the entity, its predecessors, assignors,
successors and assigns, any entity controlling, controlled by, or under
common control with it (by majority voting ownership or power to direct
management or policies), and any coordinating joint venture or funded
proxy. Excluded Parties also include (A) officers, directors, employees,
contractors, and agents, solely while acting for such a Controlled Group;
and (B) any third-party cloud distributor, marketplace, or hosting
intermediary, solely while and to the extent it hosts, fine-tunes,
evaluates, operates, or commercially distributes a model or service whose
restriction or gating triggers Section 2(a)(i) or 2(a)(ii) for an Excluded
Party, or supplies it training or evaluation data (never its unrelated
products, open-source teams, or non-Excluded customer workloads).
(b) Safe Harbors. Conduct as to a model does not trigger Section 2(a) if
the Controlled Group (i) publicly releases unrestricted weights of the
uncapped or gated model (or a substantially equivalent one) for public use
and research. Nor is an entity excluded solely for: (ii) narrow safeguards
strictly against unlawful acts, CSAM, non-consensual intimate imagery,
CBRN weapons, or unauthorized active cyberattacks or malware, never as a
pretext for Section 2(a) conduct; (iii) mandatory sanctions, export
controls, or binding law; (iv) one non-commercial pre-release testing,
red-teaming, or rollout window of up to 90 consecutive days from earliest
external access across a model family, not reset by renaming or
relaunching, after which the model goes generally available, open-weight,
or is permanently withdrawn; (v) for Section 2(a)(ii) only, strictly
internal models, non-commercial academic peer-review checkpoints up to 180
days before publication, bespoke single-client vertical models trained
predominantly on that client's proprietary data, or narrow single-domain
defensive cyber or bio vetting programs, while the Controlled Group's
general-purpose frontier models stay available on Public Terms; or (vi)
Public Terms pricing, usage quotas, or objective capacity waitlists.
(c) Excluded Uses. All reservable rights are reserved against any Excluded
Party, and any crawler, pipeline, harness, model, or service run by or for
one, to access, copy, scrape, ingest, train, post-train, reinforce,
distill, evaluate, benchmark, generate synthetic data from, modify,
distribute, or use any Covered Artifact for any purpose ("Excluded Uses").
(d) No Pass-Through; Independent Users; Good Faith. No licensee or data
intermediary may sublicense, transfer, sell, curate, or knowingly supply a
Covered Artifact for use by an Excluded Party; mere public hosting is not
a breach. Notwithstanding any other provision of this license, an
independent non-Excluded licensee may send any Covered Artifact to any
third-party AI service for its own non-Excluded purposes, and that service
may only perform ephemeral session-scoped inference, transient prompt
caching, and legally required security and abuse logging strictly for that
licensee (transient tokenized caches need not retain notices). No right is
granted to that service, including via its terms of service, to retain it
beyond that scope or for any other Excluded Use. Non-Excluded licensees
are not in breach for good-faith dealings with a party not publicly
announced as an Excluded Party, absent actual knowledge or written notice.
(e) Status Flip, Exit Ramp, Termination, Severability. On becoming an
Excluded Party, an entity's rights end immediately and prospectively: no
rights in later versions and no new or continuing Excluded Use on any
copy, though its earlier compliant artifacts do not retroactively
infringe. It and every member of its Controlled Group, including
later-formed ones, stay excluded (within any Section 2(a)(A)-(B) limit)
until 30 consecutive days of publicly verifiable cure of all triggering
conduct (e.g., satisfying Section 2(b)(i)); a Section 2(a)(B) intermediary
is cured 30 consecutive days after ceasing the covered activity, or when
its principal completes its cure; prospective rights then resume
automatically, without excusing prior infringement or overriding an
uncured breach termination. Any breach of Section 1 or 2 ends the
breaching party's rights; a non-Excluded licensee curing an unintentional
breach within 30 days of written notice is reinstated. Compliant
downstream recipients are unaffected. If any term is unenforceable, the
rest survives and no right passes to any Excluded Party, as far as lawful.

3. DISCLAIMER. THE WORK IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN
NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE WORK OR THE USE
OR OTHER DEALINGS IN THE WORK.
