> **2026 AI Vibe Coding 大赛 · 说出来，做出来 / Say It. Build It. 参赛作品**
> 香港中文大学（深圳）人文社科学院跨文化交流学科部
>
> **Submission for the 2026 AI Vibe Coding Competition · Say It. Build It.**
> School of Humanities and Social Science, The Chinese University of Hong Kong, Shenzhen

# TAROT ATLAS · 本机塔罗图谱 / Local Oracle

**一句话 / One-liner**

给需要把模糊感受整理成可行动线索的人，一个离线优先、低压力、可自省的塔罗式自我对话工具。

An offline-first, low-pressure self-reflection tool that turns a vague question into a structured conversation through tarot imagery.

**可运行作品 / Live demo**

> 部署后把这里替换成你的公开地址：`https://YOUR-DOMAIN/tarot-atlas/`
>
> Replace this after deployment with your public URL: `https://YOUR-DOMAIN/tarot-atlas/`

**双语 README / Bilingual README:** 本文件 / this file  
**AI 协作日志 / AI collaboration log:** [AI_COLLABORATION_LOG.md](AI_COLLABORATION_LOG.md)  
**提交填写稿 / Submission copy:** [SUBMISSION_COPY.md](SUBMISSION_COPY.md)

![TAROT ATLAS desktop](screenshots/home-desktop.png)

---

## 中文

### 1. 它解决什么问题

很多自我反思工具要么要求登录、上传隐私，要么把复杂处境压缩成一句“运势”。TAROT ATLAS 面向不确定时期的普通用户，尤其是希望保留隐私、又想要一个仪式感入口的人：

- 不必注册账号；
- 不必把问题交给云端；
- 不必先相信某种命理体系；
- 用一个可触摸的抽牌流程，把模糊感受转化成可观察、可行动的小步骤。

它不是预测机器。牌面是叙事脚手架，最终决定仍由使用者做出。

### 2. 核心功能

- **78 张完整牌面**：22 张大阿卡纳 + 56 张小阿卡纳，全部为程序化 SVG，可离线渲染。
- **四种牌面风格**：
  - 莫奈暗影 / MONET NOCTURNE（默认）
  - 夜祷叙事 / NOCTURNE
  - 星图仪轨 / ASTRAL
  - 黑曜浮雕 / OBSIDIAN
- **五种牌阵**：单牌指引、时间之流、关系之镜、十字路口、七芒星；按二维位置而非单行排布。
- **三轮深度澄清**：关注领域、时间锚点、具体情境；回答只留本机。
- **结构化报告**：牌面直读、核心张力、环境镜像、行动与观察信号。
- **在线 AI 深谈（可选）**：OpenAI-compatible 端点、SSE 流式输出；支持自建服务端代理，不让生产密钥进入公开页面。
- **摄像头 / 指针手势（可选）**：默认关闭，只在使用者主动开启并点击“启用镜头”后请求权限；拒绝权限不影响手动流程。
- **历史、复制、PNG 导出**：报告保存在本机 localStorage，最多 30 份。
- **移动端适配**：320 / 375 / 390 / 1024 / 1280 / 1440 宽度均检查过，无横向溢出。

![Monet cards](screenshots/monet-cards.png)

### 3. 莫奈暗影牌面与 78 张核心意象表

项目作者提供了 78 张牌的 prompt 数据表，其中每张牌包含 `core_elements`。本项目把 78 条核心意象映射到 78 张现有牌，并转译为程序化 SVG 图层：

- 莫奈式深紫、午夜蓝、炭黑底色；
- 斑驳光点、薄雾、水面反射与睡莲/花叶；
- 可见短笔触与金色高光；
- 从 `core_elements` 识别 moon / sun / star / tower / wheel / boat / dog / horse / key / eye / hand / crown / skull / tree / mountain / lantern / mirror / anchor / flower 等母题，并生成对应金色线稿；
- 金色几何边框与局部莫奈式色阶。

这是**程序化 SVG**，不是调用 Midjourney 或其他图像模型生成的位图。这样做的原因是：单文件、离线可用、无外部图片依赖，并且 78 张牌可以在同一套语汇里保持稳定。JSON 中的 `full_prompt` 仍可用于后续额外生成 AI 位图版本。

### 4. 如何运行

**本地直接打开**

双击 `index.html` 即可。推荐用现代 Chrome / Edge / Safari。

**本地 HTTP（推荐用于测试 AI 深谈）**

```bash
cd tarot-atlas
python -m http.server 8080
```

打开 `http://localhost:8080/`。

**公开部署**

1. 把整个 `tarot-atlas` 文件夹上传到 Netlify Drop、Cloudflare Pages、Vercel 或 GitHub Pages。
2. 确认 `index.html` 位于站点根目录或子目录。
3. 把公开地址填入本 README 顶部的 Live demo，并把 README / AI 日志一起放在同一目录，方便评审访问。

无需构建、无需 npm。

### 5. 隐私与安全边界

- 默认不联网；匿名身份、牌灵种子、报告、历史、设置均保存在浏览器 localStorage。
- 摄像头默认关闭；只有主动开启并点击启用镜头后才请求权限。
- 在线 AI 深谈需要使用者主动在设置中开启，并配置自己的端点 / 代理；否则只使用本地规则引擎。
- 生产部署不要把 API Key 直接写进公开页面；请使用服务端代理和额度限制。
- 本工具 18+，仅用于娱乐与自我探索，不构成医疗、心理诊断、法律、投资或命理断言；不预测具体日期、金额、人名、生死或疾病结果。
- 没有真人用户研究数据，也没有收集真实用户隐私；UI 测试使用本地合成状态。

### 6. 目录

```
tarot-atlas/
├── index.html                  # 单文件应用（无需构建）
├── README.md                   # 本文件
├── AI_COLLABORATION_LOG.md     # AI 协作日志
├── SUBMISSION_COPY.md          # 报名表填写稿 / 提交清单
└── screenshots/
    ├── home-desktop.png
    ├── monet-cards.png
    ├── home-mobile.png
    ├── atlas-mobile.png
    └── card-styles.png
```

### 7. 已做验证

- 视觉自检 5/5：78 张牌均能生成大图/缩略图；同花色相邻牌可辨；随机 20 对牌视觉差异通过。
- 四种风格切换验证；默认莫奈暗影；旧 `nocturne` 设置会一次性迁移。
- 320 / 375 / 390 / 1024 / 1280 / 1440 布局检查，无横向滚动。
- 深谈、抽牌、翻牌、历史、报告、PNG 导出、菜单/键盘/焦点基本路径已人工测试。
- AI 深谈的 SSE 流式解析通过模拟端点验证；真实线上回答需要配置 API Key 或代理。

### 8. 已知限制

- 牌义是这一原型的叙事版本，不是唯一解释；逆位不代表“坏”。
- 程序化牌面追求稳定风格与离线可用，不等同于手绘或 AI 绘画的细节密度。
- 摄像头手势是可选增强，依赖浏览器权限与设备性能；手动流程始终保留。
- 没有真实用户反馈数据；本次提交不声称做过用户访谈。

### 9. 视觉与文本来源

- 牌面构图思路参考 Stillpoint Tarot 的经典分区（人物、象征物、数字、标题），**没有复制其图片或素材**：<https://www.stillpointtarot.com/zh/cards>
- 78 张核心意象表由项目作者提供；代码中只内联 `core_elements` 与风格参考，不包含第三方图像。
- 应用代码、UI 文案与 SVG 生成逻辑由本项目完成。

### 10. 参赛署名

本项目按赛事要求，在作品首页与双语 README 开头加注统一署名：

> 2026 AI Vibe Coding 大赛 · 说出来，做出来 / Say It. Build It. 参赛作品  
> 香港中文大学（深圳）人文社科学院跨文化交流学科部

如果组委会后续提供了逐字版统一署名，请以组委会版本替换以上两行，同时保留在 `index.html` 页脚与 README 顶部。

---

## English

### 1. What it solves

Most reflection tools either require an account, upload private context, or reduce a complicated situation to a one-line fortune. TAROT ATLAS is for people who want a private, low-pressure ritual for turning a vague feeling into observable, actionable next steps:

- no account;
- no mandatory cloud;
- no requirement to believe a particular divination system;
- a tactile draw flow that turns a blurry question into a small, testable action.

It is not a prediction machine. The cards are a narrative scaffold; the user keeps the decision.

### 2. Highlights

- **All 78 cards** as procedural, offline SVG.
- **Four visual styles**: Monet Nocturne (default), Nocturne, Astral, Obsidian.
- **Five spreads** arranged in two-dimensional boards rather than one long row: single, time, mirror, crossroads, septagram.
- **Three-round deep clarification**: focus, time anchor, concrete situation.
- **Structured reports**: direct reading, core tension, environmental mirror, actions and observation signals.
- **Optional AI deep chat**: OpenAI-compatible endpoint, SSE streaming, and server-proxy support for production.
- **Optional camera / pointer gestures**: off by default; permission is requested only after an explicit “enable camera” action.
- **History, copy, PNG export**: reports stay in local storage (up to 30).
- **Responsive**: checked at 320 / 375 / 390 / 1024 / 1280 / 1440 px with no horizontal overflow.

### 3. Monet Nocturne and the 78-prompt dataset

The author supplied a 78-card prompt dataset with per-card `core_elements`. The app maps all 78 records onto the existing cards and translates them into procedural SVG layers:

- deep violet, midnight blue and charcoal ground;
- dappled light, mist, water reflections, lily/flower motifs;
- visible short brush strokes and gold highlights;
- motif recognition for moon, sun, star, tower, wheel, boat, dog, horse, key, eye, hand, crown, skull, tree, mountain, lantern, mirror, anchor, flower, and more;
- gold geometric frame and localized Monet-like tonal grading.

This is **procedural SVG**, not a Midjourney or image-model bitmap. It keeps the project single-file, offline-capable, and consistent across all 78 cards. The `full_prompt` field can still be used to generate an additional AI-painted edition later.

### 4. Run

Open `index.html` directly, or:

```bash
cd tarot-atlas
python -m http.server 8080
```

Then visit `http://localhost:8080/`.

For public submission, upload the whole folder to Netlify Drop, Cloudflare Pages, Vercel or GitHub Pages. No build step is required.

### 5. Privacy and boundaries

- Offline by default; identity, spirit seed, reports, history and settings stay in localStorage.
- Camera is off by default and requires an explicit opt-in.
- Online AI chat requires the user to enable it and configure an endpoint/proxy; otherwise the local rule engine is used.
- Do not ship production API keys in public HTML; use a server-side proxy with rate limits.
- 18+; entertainment and self-reflection only. Not medical, psychological, legal, investment or divination advice.
- No real-user research data was collected; UI testing used local synthetic state.

### 6. Validation

- Visual self-check 5/5: 78 cards generate full/thumb art, adjacent same-suit cards remain distinguishable, 20 random pairs differ.
- Four styles switch correctly; default is Monet Nocturne; old `nocturne` setting migrates once.
- Responsive checks at 320 / 375 / 390 / 1024 / 1280 / 1440 px.
- Draw, reveal, history, report, PNG export, menu, keyboard/focus paths tested.
- AI chat SSE streaming verified with a mock endpoint; live answers require an API key or proxy.

### 7. Known limitations

- Card meanings are one narrative interpretation, not the only one; reversal does not mean “bad”.
- Procedural art prioritises consistency and offline use over the density of hand-painted or AI-painted illustration.
- Camera gestures are an optional enhancement and depend on permissions/device performance; manual controls always remain.
- No real-user feedback was collected for this submission.

### 8. Credits

- Composition structure inspired by Stillpoint Tarot’s classic zones (figure, symbol, number, title); no images or assets were copied: <https://www.stillpointtarot.com/zh/cards>
- The 78-card `core_elements` dataset was provided by the project author.
- Application code, UI copy and SVG generation are original to this project.

### 9. Official attribution

> 2026 AI Vibe Coding 大赛 · 说出来，做出来 / Say It. Build It. 参赛作品  
> 香港中文大学（深圳）人文社科学院跨文化交流学科部

If the organisers provide exact attribution wording, replace these two lines both here and in the `index.html` footer.
