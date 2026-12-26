# 京东拼图滑块纯协议与缺口识别（PC 端 / M 端 m.jd.com）

> 京东 jcap 拼图滑块（`tp=30`）的纯 Python 协议还原、缺口识别与轨迹研究，覆盖 **PC 端** 与 **M 端（m.jd.com）**：不依赖浏览器、不依赖 Node / JS 引擎，不接第三方打码。PC 端已端到端闭环；M 端协议层与识别层已打通，提交边界如实标注。

**关键词 / Keywords**：`京东` · `京东验证码` · `京东拼图滑块` · `京东滑块` · `JD CAPTCHA` · `JD puzzle slider` · `jcap` · `PC 端` · `M 端` · `m.jd.com` · `拼图滑块` · `滑块验证码` · `缺口识别` · `掩膜 ZNCC` · `轨迹建模` · `纯算` · `pure Python` · `OpenCV` · `numpy`

## 如果你正在遇到这些问题

- 京东拼图滑块距离明明滑对了，提交还是 `16807 / 16130`
- 拼图块 MIME 写的是 `image/jpg`，实际取出来是透明图；按颜色或边缘匹配总被白描边带偏 8–12px
- 缺口在深色填充、浅色描边、压暗、模糊等不同画法下表现不一样，单一匹配路线不稳
- 图片原图尺寸和页面显示尺寸不一致，画布位移没换算，识别结果全错
- 用稀疏轨迹（几十个点）距离全对也过不了；加密集轨迹后又不知道总时长该多快
- 连续提交几次后返回 `15103 操作过于频繁`，越重试封得越久
- 把 PC 端的令牌格式搬到 M 端，直接 `11008 加载异常`
- 换随机 IV 或重新加密，明明明文没变却被拒
- M 端（m.jd.com）在纯 HTTP 下能出拼图题，但提交始终 `16130`

## 做了什么

### 1. 京东拼图滑块协议层（PC 端）

- 纯 Python 还原 PC 端 `取会话 → fp → check 出题 → 提交答案 → vt 票据` 全链路，不跑浏览器、不跑 Node。
- 处理 PC / M 两端独立信令：PC 与 M 的信封、字段、轨迹编码不同，不能互相套用；跨端混淆会直接触发令牌层拒绝。
- 纯 HTTP 从登录页现取会话，不依赖一次性录制参数；每轮流程只多一个页面 GET。
- 以错误码分层定位：`11006` / `11008` 是令牌层（加密信封、IV、前缀不匹配），`16102` 是距离接近但未命中，`16130` 是行为 / 环境评估被拒，`15103` 是频控，`16807` 是通用校验失败。
- 单文件同时提供 HTTP 服务与单次运行入口，配置集中在文件顶部。

### 2. 京东拼图滑块协议层（M 端 m.jd.com）

- 纯 HTTP + iPhone UA 重走 M 端登录链路：拿会话 → `fp` → `check` 出题 `tp=30`，全程 `requests`，不依赖浏览器。
- 拆出 M 端与 PC 端的差异：M 端信封、轨迹段编码、尺寸口径、指纹环境都与 PC 不同；用 PC 模板套 iPhone UA 会被判环境不一致。
- 实测状态：协议层 `fp` / `check` 均 `code=0`，`tp=30` 拼图题图（275×170 底图 + 透明拼图块）正常下发；缺口识别直接复用同一套多路掩膜匹配。
- **提交边界**：M 端纯 HTTP 拿到的 `tp=30` 是降级分支，多种轨迹与指纹口径都试过，提交仍返回 `16807 / 16130`。有头环境对照片段显示 m.jd.com 真机题型是 `tp=3` 手势连线，不是拼图滑块。因此这里只把 M 端标为「协议 + 识别打通，提交未闭环」，不写成通过率。

### 3. 缺口识别：四路掩膜 ZNCC + 内环投票

- 拼图块实为带 alpha 的 PNG，用 alpha 取包围盒，不靠颜色。
- 四路互补匹配：全掩膜灰度、全掩膜彩色、拼图块内边界环灰度、内环彩色；按小窗口聚簇投票，簇内峰值加权，输出亚像素级位移。
- 深色填充洞、亮色描边洞、压暗洞、模糊洞分别由不同路线兜底；Sobel 边缘能量和跨边界环因为会被白描边带偏，已从主路线剔除。
- 识别不依赖站点、不依赖网络、不用模型，只看两张图；单次匹配毫秒级。
- 画布坐标系单独换算：答案用的是显示画布坐标，不是原图坐标。

### 4. 拟人轨迹：密集采样 + 速度剖面

- 稀疏轨迹（27 点 / 60 点）即使距离完全正确也会被拒；改为百点级密集采样后稳定通过。
- 轨迹不只考虑起点和终点：包含真人速度剖面重采样、起手加速、中段速度波动、尾部过冲回修、有界纵向抖动、不固定间隔。
- 浏览器侧按截止时间配速：避免逐点等待把总时长拖慢一倍，总速率本身就是风控特征。
- 轨迹点、dt、位移三者一致；不靠随机填充，也不靠固定模板。

### 5. 频控与工程化

- 同 IP 短时间大量提交会触发 `15103 操作过于频繁`，挑战图还能取，只有提交被挡；封禁是粘性的，硬重试会越封越久。
- 默认答题节奏 ≥10s/轮，命中频控后长退避（60s 起指数翻倍）。
- PC 端单轮约 0.9–1.0s；单文件同时支持单次运行和 HTTP 服务，返回 `vt` 票据与 `si` 会话。

## 实测结果

| 项目 | 结果 | 说明 |
|---|---|---|
| PC 端拼图滑块端到端 | 连续 26 次挑战，首打 **25/26 ≈ 96%**；带一次失败重试约 **100%**；单轮约 **0.9–1.0s** | 纯 Python（requests + Pillow + numpy），无浏览器 / Node；通过后返回 `vt` 票据 |
| 缺口识别（真实 JD 真值 15 条） | **MAE 0.08px**，最大 0.31px，≤3px **100%** | 含深色填充、亮描边、压暗等洞型 |
| 缺口识别（画布口径） | **15/15 ≤0.5px** | 原图位移换算到页面显示坐标后验证 |
| 缺口识别（跨厂合成 160 条） | MAE 1.07px，≤3px **99%**，0 退化 | 4 种洞渲染 × 40 张底图 |
| M 端（m.jd.com）协议层 | `fp` / `check` 均 `code=0`，`tp=30` 正常出题，识别复用 | 纯 HTTP + iPhone UA，无浏览器 |
| M 端（m.jd.com）提交 | 仍返回 `16807 / 16130`，**未闭环** | `tp=30` 为降级分支；有头真机环境下发 `tp=3` 手势题，非拼图分支 |

## 已知边界

- **PC 端已闭环，M 端提交未闭环**：m.jd.com 的 `tp=30` 拼图在纯 HTTP 下能出题、能识别，但提交被行为 / 环境评估拒绝；真机有头环境下发的是另一种题型。这里不把 M 端写成可通过。
- PC 与 M 端信令不通用：PC 的信封、字段和轨迹段编码不能直接套到 M 端；硬套会 `11008`。
- 令牌层绑定本题 IV / 前缀，换随机 IV 重加密会被拒；这是协议约束，不是识别问题。
- 频控 `15103` 与坐标、轨迹无关；高频提交会进入粘性封禁，必须降频和长退避。
- 极小位移（<110px）偶发失败，重试可覆盖；PC 端模板与风控版本升级时可能需要重录，但识别与轨迹层不受影响。
- 识别依赖题图 `b1 + b2` 两图；只有单张底图时对京东深色填充洞无法稳定定位。
- 这里只记录思路、架构与指标，**不公开核心代码、密钥、IV、接口参数、轨迹模板、信令字段和可直接复用的成品**。

## 相关专题

- [Imperva reese84 纯算](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager 纯算](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest 极验纯协议与识别](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [网易易盾验证码纯协议与识别](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [腾讯验证码纯协议与点选识别](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [hCaptcha 协议还原与 hsw 补环境（Steam / Stripe）](https://github.com/zcx2077/hcaptcha-protocol)
- [抖音七神纯算](https://github.com/zcx2077/douyin-qishen-pure-python)
- [抖音滑块 App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok 滑块 App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [航空航司爬虫](https://github.com/zcx2077/airline-flight-data-crawler)
- [回到主页](https://github.com/zcx2077/zcx2077)

## 技术交流

- QQ：**262076739**（备注 GitHub）
- Telegram：[bibilabu4399](https://t.me/bibilabu4399)
- 可以聊：京东拼图缺口识别、掩膜 ZNCC、轨迹速度剖面、PC / M 端信令差异、`16130` / `15103` / `11008` 错误码定位
- 不公开：核心实现代码、密钥、IV、接口参数、轨迹模板、信令字段、可直接复用的成品

> 仅用于自有业务或获得授权的安全测试；不提供针对未授权目标的攻击工具。

---

## English

> Pure-Python protocol restoration, gap detection, and trajectory research for the JD jcap puzzle slider (`tp=30`), covering **PC** and **M-site (m.jd.com)**: no browser, no Node / JS engine, no third-party solving service. PC is closed-loop end to end; M-site protocol and recognition layers are working, with the submission boundary stated honestly.

**Keywords**: `JD CAPTCHA` · `JD puzzle slider` · `JD slider` · `jcap` · `PC` · `M-site` · `m.jd.com` · `puzzle slider` · `slider captcha` · `gap detection` · `masked ZNCC` · `trajectory modeling` · `pure Python` · `OpenCV` · `numpy`

### Problems this work addresses

- The puzzle slider distance is right, yet submission still returns `16807 / 16130`
- The puzzle piece claims `image/jpg` but is actually transparent; color or edge matching gets pulled 8–12px off by the white outline
- Holes are rendered in different styles — dark fill, light outline, dimmed, blurred — and a single matching route is unstable
- Image pixels and rendered page size differ; forgetting the canvas conversion makes every coordinate wrong
- Sparse trajectories (a few dozen points) fail even with the exact distance; dense trajectories raise the question of total pacing
- After a few submissions, `15103 operation too frequent` appears and retrying only extends the block
- Reusing the PC token format on M-site returns `11008 load error`
- Re-encrypting with a random IV fails even when the plaintext is unchanged
- M-site (m.jd.com) issues a puzzle over pure HTTP, but submission always returns `16130`

### What I did

#### 1. JD puzzle slider protocol (PC)

- Pure-Python reconstruction of the PC `session → fp → check challenge → submit answer → vt ticket` chain, with no browser and no Node.
- Handled PC / M-site protocol differences separately: envelope, fields, and trajectory encoding differ and are not interchangeable; mixing them triggers token-layer rejection.
- Fetches a fresh session from the login page over pure HTTP with no one-time recorded parameters; each round adds only a single page GET.
- Error-code triage by layer: `11006` / `11008` are token-layer failures (envelope, IV, or prefix mismatch), `16102` is a near-miss distance, `16130` is behavioral / environment rejection, `15103` is rate control, `16807` is a general verification failure.
- Single file provides both an HTTP service and a one-shot mode, with configuration at the top.

#### 2. JD puzzle slider protocol (M-site m.jd.com)

- Rebuilt the M-site login chain with pure HTTP + iPhone UA: obtain session → `fp` → `check` issues `tp=30`, all with `requests`, no browser.
- Separated M-site differences from PC: envelope, trajectory segment encoding, dimension conventions, and fingerprint environment all differ; PC templates with an iPhone UA are judged inconsistent.
- Measured status: `fp` / `check` both return `code=0`, and the `tp=30` puzzle images (275×170 base + transparent piece) are issued normally; gap detection reuses the same multi-route masked matcher.
- **Submission boundary**: the pure-HTTP `tp=30` on M-site is a downgraded branch; multiple trajectory and fingerprint variants all still return `16807 / 16130`. Headed comparison shows m.jd.com issues a `tp=3` gesture challenge on a real device, not the puzzle slider. M-site is therefore labeled "protocol + recognition working, submission not closed" with no pass-rate claim.

#### 3. Gap detection: four-route masked ZNCC + inner-ring voting

- The piece is actually an alpha PNG; the bounding box comes from alpha, not color.
- Four complementary routes: full-mask gray, full-mask color, inner-boundary-ring gray, and inner-ring color; small-window cluster voting with peak-weighted averaging yields sub-pixel displacement.
- Dark-fill, bright-outline, dimmed, and blurred holes are covered by different routes; Sobel edge energy and cross-boundary rings were removed from the main path because the white outline biases them.
- Site-agnostic, network-free, model-free: only the two images are needed; matching takes milliseconds.
- Canvas coordinates are converted separately: answers use rendered canvas coordinates, not raw image pixels.

#### 4. Human-like trajectory: dense sampling + speed profile

- Sparse trajectories (27 / 60 points) are rejected even with the exact distance; dense hundred-point sampling passes reliably.
- Trajectory is more than start and end: resampled human speed profile, initial acceleration, mid-move fluctuation, tail overshoot and correction, bounded vertical jitter, and non-constant intervals.
- Browser-side pacing uses deadlines: per-point sleeps can double total duration; total speed itself is a risk feature.
- Points, dt, and displacement stay consistent; no random padding or fixed template.

#### 5. Rate control and engineering

- Rapid submissions from one IP trigger `15103 operation too frequent`: challenges still load, only submission is blocked; the block is sticky and aggressive retries make it worse.
- Default pace is ≥10s per round, with long exponential backoff (starting at 60s) after hitting rate control.
- PC round takes about 0.9–1.0s; the single file supports one-shot and HTTP service modes, returning the `vt` ticket and `si` session.

### Results

| Item | Result | Notes |
|---|---|---|
| PC puzzle slider end to end | 26 consecutive challenges, first-attempt **25/26 ≈ 96%**; about **100%** with one retry; **0.9–1.0s** per round | Pure Python (requests + Pillow + numpy), no browser / Node; returns `vt` on success |
| Gap detection (15 real JD ground-truth samples) | **MAE 0.08px**, max 0.31px, ≤3px **100%** | Covers dark-fill, bright-outline, and dimmed holes |
| Gap detection (canvas coordinates) | **15/15 ≤0.5px** | Verified after converting image displacement to rendered page coordinates |
| Gap detection (160 cross-vendor synthetic samples) | MAE 1.07px, ≤3px **99%**, 0 regressions | 4 hole renderings × 40 base images |
| M-site (m.jd.com) protocol | `fp` / `check` both `code=0`, `tp=30` issued, recognition reused | Pure HTTP + iPhone UA, no browser |
| M-site (m.jd.com) submission | Still `16807 / 16130`, **not closed** | `tp=30` is a downgraded branch; headed real-device environment issues a `tp=3` gesture challenge instead |

### Known limits

- **PC is closed-loop; M-site submission is not**: m.jd.com `tp=30` can be fetched and recognized over pure HTTP, but submission is rejected by behavioral / environment scoring; a headed real-device environment gets a different challenge type. M-site is not presented as passing.
- PC and M-site signaling is not interchangeable; forcing PC envelopes, fields, or trajectory encoding onto M-site returns `11008`.
- Token layer is bound to the challenge IV / prefix; re-encrypting with a random IV is rejected — a protocol constraint, not a recognition issue.
- Rate control `15103` is unrelated to coordinates or trajectory; high-frequency submission causes a sticky block and requires lower pace plus long backoff.
- Very small displacement (<110px) occasionally fails and is covered by retry; the PC template may need re-recording after risk-control upgrades, while recognition and trajectory layers are unaffected.
- Detection relies on both `b1` and `b2`; with only a single base image, JD dark-fill holes cannot be localized reliably.
- Only approach, architecture, and metrics are documented here; **core code, keys, IVs, endpoint parameters, trajectory templates, signaling fields, and ready-to-use end products are not published**.

### Related topics

- [Imperva reese84 pure Python](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager pure Python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest pure protocol & recognition](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [NetEase Yidun CAPTCHA pure protocol & recognition](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [Tencent CAPTCHA pure protocol & click recognition](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [hCaptcha protocol & hsw environment patching (Steam / Stripe)](https://github.com/zcx2077/hcaptcha-protocol)
- [Douyin Qishen pure Python](https://github.com/zcx2077/douyin-qishen-pure-python)
- [Douyin slider App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok slider App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [Airline flight data crawler](https://github.com/zcx2077/airline-flight-data-crawler)
- [Back to profile](https://github.com/zcx2077/zcx2077)

### Technical exchange

- QQ: **262076739** (just mention GitHub)
- Telegram: [bibilabu4399](https://t.me/bibilabu4399)
- Happy to discuss: JD puzzle gap detection, masked ZNCC, trajectory speed profiles, PC / M-site signaling differences, `16130` / `15103` / `11008` error-code diagnosis
- Not shared: core implementation code, keys, IVs, endpoint parameters, trajectory templates, signaling fields, or ready-to-use end products

> For own business or authorized security testing only; no attack tools for unauthorized targets.
