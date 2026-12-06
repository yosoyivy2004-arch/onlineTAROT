> **2026 AI Vibe Coding 大赛 · 说出来，做出来 / Say It. Build It. 参赛作品**
> 香港中文大学（深圳）人文社科学院跨文化交流学科部
>
> **Submission for the 2026 AI Vibe Coding Competition · Say It. Build It.**
> School of Humanities and Social Science, The Chinese University of Hong Kong, Shenzhen

# AI 协作日志 / AI Collaboration Log

**作品 / Project:** TAROT ATLAS · 本机塔罗图谱 / Local Oracle  
**记录日期 / Log date:** 2026-12-06  
**参赛者 / Participant:** 请填写姓名与学号 / fill in name and student ID  
**协作方式 / Mode:** 人机协作开发，非代做 / human–AI co-development, not ghostwriting

---

## 1. 使用的 AI 工具与平台 / Tools and platforms

| 工具 / Tool | 用途 / Use |
|---|---|
| **DeepSeek Harness**（DeepSeek coding agent） | 代码实现、重构、SVG 生成器、CSS 响应式布局、测试脚本、文档草稿 |
| **Microsoft Edge + CDP** | 本地页面视觉检查、DOM 尺寸测量、截图、菜单/聊天/牌阵交互测试 |
| **本地 Node.js 运行时** | 语法检查、生成卡面总览图、验证 78 张牌的数据映射 |
| 无 / none | **没有使用 Midjourney、Stable Diffusion 或其他图像生成模型**；牌面是程序化 SVG |

**没有使用**：真实用户访谈数据、真实 API Key、生产环境摄像头素材、第三方付费素材库。

---

## 2. 人机分工 / Division of work

| 环节 / Stage | 人 / Human | AI / AI |
|---|---|---|
| 产品方向与边界 | 提出“暗黑神秘学塔罗 + 本机离线 + 可选 AI”的方向；明确 18+ 与隐私边界 | 把方向拆成信息架构与交互流程 |
| 视觉方向 | 提供 Terranova / Stillpoint 参考，要求保留原有暗黑风格；后要求重新处理手机布局与牌阵分布 | 转译为玻璃面板、纵向导引线、索引抽屉、斜切按钮、二维牌阵 |
| 牌面数据 | 提供 78 张 `prompt` JSON 与莫奈暗黑印象派风格要求 | 映射 78 条 `core_elements`，生成莫奈暗影图层与核心符号 |
| 手机端返工 | 反馈“手机打开布局有问题”，要求重新尝试 | 定位并移除 `body{min-width:1180px}`，重做断点、头图、报告、设置、AI 面板 |
| 牌阵展示 | 要求“不要一字排开、把牌与牌间距拉大、方便手势/触控选择” | 为 5 个牌阵定义二维坐标、加间距、同步缩略图、加激活描边 |
| 验收与取舍 | 由参赛者最终检查是否代表自己的作品与观点 | 提供多个选项、说明取舍与限制，不替参赛者做最终提交决定 |

> 说明：本日志按实际对话与工作过程整理。没有虚构用户访谈、没有声称做过未做的真人测试。

---

## 3. 时间线 / Timeline

### 2026-12-05 · 原型与视觉方向

- 参赛者提出单文件 `TAROT_ATLAS` 塔罗应用方向，要求保留暗黑、极简、神秘学气质。
- AI 审计现有 78 张程序化牌面，发现原先生成器可以工作，但牌面细节、移动端布局、牌阵展示与在线深谈都还不完整。
- AI 实现三套牌面风格（夜祷叙事 / 星图仪轨 / 黑曜浮雕），加入玻璃面板、塔罗背景、纵向导览线、索引抽屉与斜切 CTA。
- AI 增加可选在线 AI 深谈：上下文注入、SSE 流式解析、服务端代理模式、安全中断。
- 测试：78 张牌生成、5/5 视觉自检、1440/1280 布局检查。

### 2026-12-05 23:29 · 手机布局返工

- 参赛者反馈：手机打开页面布局有问题。
- AI 用 390 × 844 的真实移动视口复现，发现根因是 `body` 上写死的 `min-width:1180px`：视觉视口 390px，但布局视口被撑到 1180px，内容整体偏移。
- AI 移除固定最小宽度，补充 1100 / 900 / 640 / 480px 断点，重做：
  - 手机 Header：品牌 + 菜单 + 设置；
  - 单列首页、设置、报告、深度问卜；
  - Atlas 双列；
  - AI 深谈全屏；
  - 手机牌阵翻牌区。
- 用 390 / 375 / 320px 检查 `scrollWidth`，确认无横向滚动。

### 2026-12-06 00:16 · 牌阵二维化

- 参赛者提供一张牌阵布局参考图，要求“不要一字排开，把牌与牌之间空隙拉大，方便手势选择识别”。
- AI 把 5 个牌阵从单行 Grid 改为二维坐标：
  - 单牌：中心；
  - 时间之流：当下在上、来路/去路分居左下/右下；
  - 关系之镜：四个角，中间留空；
  - 十字路口：标准十字；
  - 七芒星：3×3 环绕。
- 同步修改牌阵选择卡里的二维缩略图。
- AI 第一次把“时间之流”的坐标顺序写错，导致“来路”出现在顶部；测试时发现后，把 cells 顺序改为 `[[1,2],[2,1],[3,2]]`，并在后续截图检查中确认。
- 增加激活牌位金色描边，给触控/手势瞄点更明确的视觉反馈。
- 测试：390px 七芒星 3×3、桌面 7 张牌、时间之流 V 形，均无横向溢出。

### 2026-12-06 00:30 · 莫奈暗影牌面

- 参赛者提供 `莫奈暗黑印象派塔罗牌_78张_prompt数据.json`。
- AI 解析 78 条记录，按英文牌名映射到现有 78 张牌；验证 `missing=0`。
- AI 新增 `monetCore` 数据与 **莫奈暗影 / MONET NOCTURNE** 风格，并把默认风格迁移到莫奈暗影：
  - 深紫、午夜蓝、炭黑；
  - 金色与空灵紫色光；
  - 斑驳光点、水面反射、睡莲/花叶、薄雾；
  - 76 道可辨短笔触 + 粗高光笔触；
  - 从 `core_elements` 识别 30+ 母题并生成金色符号；
  - 金色几何边框、局部色彩增强。
- 第一版莫奈牌面被 AI 自己判定为“像雾团、主体不够清楚”，主动减少大块模糊椭圆、增加细笔触与对比，再重新生成卡面总览检查。
- 最终保留四种风格：莫奈暗影（默认）、夜祷叙事、星图仪轨、黑曜浮雕。
- 测试：78 张牌 `unique=78/78`；视觉自检 5/5；手机 390px Atlas 可加载；风格切换正常。

### 2026-12-06 11:11 · 提交材料整理

- 参赛者提供赛事报名页，要求按提交要求生成文件。
- AI 从报名页提取必交材料：
  1. 可运行作品链接；
  2. 双语 README 链接；
  3. AI 协作日志链接；
  4. 演示录屏（选填，≤1 分钟，One Drive）。
- AI 增加作品首页统一署名；生成双语 README、AI 协作日志、报名表填写稿与提交文件夹。
- 因报名页只说明“按官方要求加注统一署名”，未给出逐字版文本，当前署名按页面主办单位名称组合；如组委会提供逐字版本，应替换 `index.html` 页脚与 README 顶部两行。

---

## 4. 参赛者的关键判断 / Key human decisions

以下判断来自实际对话，不是代写：

1. **保留暗黑极简神秘学风格**，而不是换成参考站点的浅色页面。
2. 在 Terranova 提示词与 Stillpoint 参考之间，选择“取其结构，不复制其素材”。
3. 在手机布局失败后要求**重新尝试**，而不是接受缩小桌面版。
4. 明确要求牌阵**不要一字排开**，要拉开牌距，方便手势/触控选择。
5. 提供 78 张 JSON，并要求用莫奈暗黑印象派方向优化卡面。
6. 决定把 AI 深谈与摄像头手势保留为**可选能力**，默认不请求权限、不联网。

AI 的判断（供评审参考）：

- 拒绝把生产 API Key 直接写入公开页面，改为支持自建代理。
- 拒绝把 Stillpoint 图片直接放进项目，只使用构图逻辑。
- 没有把 78 张图直接交给图像模型，而是做程序化 SVG，保证离线与单文件。
- 在莫奈第一版效果过糊时主动回退并增强可读性。

---

## 5. AI 生成与人工修改的具体证据 / Concrete AI vs human work

### AI 完成

- 单文件应用代码、CSS、SVG 生成器、78 张牌面绘制。
- 牌阵二维布局、手机断点、报告/设置/历史/AI 面板。
- JSON 解析、78 条核心意象映射、莫奈暗影图层。
- 自动化检查脚本、截图、README 与日志草稿。
- 修复运行时错误（例如 missing `state.aiChat`、旧布局 `min-width`、时间牌阵坐标顺序）。

### 人完成 / 人决定

- 提供产品方向、参考站点、截图与 JSON。
- 决定是否保留某种视觉方向。
- 提出手机端和牌阵返工要求。
- 最终验收、提交、填写个人资料与比赛声明。
- 对任何对外文案、署名、测试数据的真实性负责。

### 没有做

- 没有真实用户访谈或问卷数据。
- 没有调用 Midjourney / Stable Diffusion 生成牌面。
- 没有在公开环境暴露真实 API Key。
- 没有声称做过未做的真人摄像头测试；摄像头流程只做了代码路径与本地权限逻辑检查。

---

## 6. 失败、修正与验证 / Failures, fixes and validation

| 问题 / Issue | 发现方式 / Found by | 修正 / Fix |
|---|---|---|
| 手机页面整体偏移、右侧被裁切 | 390px 截图 + DOM 尺寸测量 | 移除 `body{min-width:1180px}`，重做断点 |
| 七个牌阵仍排成一行 | 390/1440 截图 | 定义二维 cells，使用 Grid 行列坐标 |
| 时间之流“来路”出现在顶部 | 读取 `gridColumn/gridRow` | 修正 cells 顺序 |
| 菜单打开后焦点落在隐藏按钮 | 浏览器焦点检查 | 关闭时回退到菜单触发器 |
| `state.aiChat` 缺失导致 boot 崩溃 | 控制台异常 | 补齐 state 字段 |
| 莫奈第一版过糊 | 卡面总览人工检查 | 减少大块模糊、增加细笔触/高光、加对比 |
| 4 个风格选项未显示 | Settings DOM 检查 | 把 `monet` 正式加入 `ART_STYLES` |

**最终验证：**

- `TAROT_ATLAS.selfCheck()` → 5/5 PASS。
- 78 张牌：`generated=78`、`unique=78/78`。
- 手机 390 / 375 / 320：无横向滚动。
- 桌面 1440 / 1280：无横向滚动。
- 四种牌面风格可切换；莫奈暗影为默认。
- AI 深谈 SSE 使用模拟端点验证；真实 API 需要提交者配置 Key 或代理。

---

## 7. English summary

This project was developed through a documented human–AI collaboration.

**AI tools used:** DeepSeek Harness (DeepSeek coding agent) for implementation, refactoring, procedural SVG art, responsive CSS, QA scripts and documentation drafts; Microsoft Edge via CDP for local visual and interaction testing; Node.js for syntax checks and asset generation.

**No image-generation model was used.** All 78 card faces are procedural SVG. The author supplied a 78-card prompt JSON; its `core_elements` were mapped by English card name onto the existing 78 cards and translated into layered SVG motifs, brushwork, mist, water reflections and gold geometry.

**Human decisions:** the participant set the product direction and the dark occult visual language; rejected the first mobile layout and asked for a second attempt; specified the two-dimensional spread layout and larger gaps; supplied the Monet JSON; chose to keep AI chat and camera gestures optional and local-first; and is responsible for final review and submission.

**AI decisions:** the agent proposed and implemented the architecture, fixed layout and state bugs, and pushed back on exposing production API keys or copying reference images. It also rejected its own first Monet iteration when it looked too blurry, then reduced the large blurred shapes and added finer brush detail.

**Not done:** no real-user interviews, no fabricated feedback, no AI-generated bitmap cards, no production API key in the public page. Test data is synthetic or local-only.

**Validation:** 78/78 cards generated; visual self-check 5/5; responsive checks at 320/375/390/1024/1280/1440; four styles switch correctly; optional AI streaming verified against a mock SSE endpoint.

---

## 8. 备注 / Notes

- 本日志可在评审期间公开；不包含 API Key、个人邮箱、真实用户数据。
- 如需补录实际开发中的额外 prompt 或截图，可继续追加到本文件，不需要重写历史。
- 统一署名：见 README 顶部与 `index.html` 页脚。
