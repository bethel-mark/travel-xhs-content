---
name: travel-xhs-content
description: 小红书旅游内容生成 Skill（GitHub 开源版）。输入景点或城市名，**自动调用 WebSearch 查实时爆款**（无联网时回退到 LLM 知识 + 速查档案），生成 6 种风格的中英文对照文案（系列打卡 / 情绪共鸣 / 反差吸引 / 治愈系 / 探险系 / 极简系）、每个风格 3 张配图的中英文 AI 生图 Prompt（含 1 最佳 + 2 备用），并给出发布时间、互动话术、跨平台适配建议。**支持联网 + 离线双模式**，无任何第三方 API 依赖。
version: 1.0.0
license: MIT
metadata:
  github:
    repo: travel-xhs-content
    homepage: https://github.com/travel-xhs-content/travel-xhs-content
---

# 🌸 Travel XHS Content · 小红书旅游内容生成

> 一句话定位：**给一个景点名，输出一份可直接发的小红书 / IG / 朋友圈 / 微博内容方案**。

本 Skill 是 [`travel-social-content`](../travel-social-content)（通用版）的小红书**专精版**：内置小红书爆款规律、标题公式、标签策略、互动话术，并把内容深度优化到小红书**种草感、口语化、视觉冲击**的核心审美。

---

## ✅ 何时调用

- 「帮我做一份 XX 市的小红书方案」「给九寨沟出个种草图文」「稻城亚丁小红书爆款标题」
- 「乐山周末 2 天 1 夜小红书攻略」「帮我写四川美食 + 打卡的小红书」
- 用户提供景点图 / 城市名，要拆出**小红书爆款标题 + 配图 Prompt + 标签组合**
- 用户想**跨平台同步**：同一份内容要发小红书 / IG / 朋友圈 / 微博
- 用户想做**系列化**旅游内容（川西小环线 / 我的中国城市巡游）

## ❌ 何时**不要**调用

- 纯商业广告 / 品牌种草文（非真实体验种草）
- 与旅游目的地无关的内容（电商、代码、纯情感文案）
- 用户只要简短问答（直接答即可，不必出完整方案）

---

## 📥 输入约定

| 字段 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `目的地` | ✅ | — | 城市名 / 景点名（如「稻城亚丁」「宜宾市」） |
| `平台` | ❌ | `小红书` | `小红书 / Instagram / 朋友圈 / 微博 / 抖音 / 视频号 / 全平台` |
| `风格` | ❌ | `情绪共鸣型` | 6 种风格见 [§3](#-3-文案风格库-6-种) |
| `张数` | ❌ | `6` | 每个风格生图 Prompt 数量（3-9） |
| `真实参考` | ❌ | — | 用户提供的参考图 URL 或文字描述（可选） |
| `场景` | ❌ | — | `周末游 / 3天2夜 / 亲子 / 情侣 / 毕业旅行 / 穷游`（可选） |

---

## 🧭 标准执行流程（6 步）

```
① 解析输入 → ② 搜索速查 → ③ 生成文案 → ④ 生图 Prompt → ⑤ 平台适配 → ⑥ 输出 Markdown
```

### Step 1 · 解析输入
提取 `目的地 / 平台 / 风格 / 张数 / 真实参考 / 场景`。
若 `目的地` 在 [`references/destinations.md`](references/destinations.md) 中存在速查档案 → **直接读取缓存**，仅做差异补充；否则进入 Step 2 全量搜索。

### Step 2 · 搜索 4 类信息（**联网 + 自动回退**）

Skill 支持两种运行模式，**优先尝试联网，失败自动回退**：

#### 🌐 模式 A：联网模式（WebSearch / WebFetch）

当 Agent 支持 `WebSearch` / `WebFetch` 工具时调用：

| 信息类型 | 推荐工具 | 搜索词模板 |
|---|---|---|
| 景点门票 / 时间 | WebSearch | `{景点} 门票 开放时间 {当前年}` |
| 爆款规律 | WebSearch | `{目的地} 小红书 爆款 2026` |
| 实时价格 / 攻略 | WebSearch / WebFetch | `{城市} 攻略 {当前年}` |
| 标签热度 | WebSearch | `{目的地} 小红书 热门话题` |
| 实测信息（视频/图文） | WebFetch | 携程/小红书/抖音 URL |

**完整联网策略**：见 [`references/web-search-strategy.md`](references/web-search-strategy.md)

#### 📴 模式 B：离线模式（LLM 内建知识 + 速查档案）

当 Agent **无 WebSearch / WebFetch 工具** 或 **联网失败**（超时/403/网络错误）时自动回退：

1. **首选**：`references/destinations.md` 速查档案（已收录 20+ 景点）
2. **兜底**：宿主 LLM 的预训练知识
3. **补充**：用户提供的参考资料 / 截图

#### ⚙️ 回退触发条件（任一即触发）

```
❌ 触发回退的条件：
  • Agent 工具列表中无 WebSearch / WebFetch
  • WebSearch 调用返回 timeout / 403 / network error
  • WebSearch 返回空结果（搜索引擎无记录）
  • 用户主动指定 web=false
```

#### 🎛️ 用户控制参数

| 参数 | 默认 | 行为 |
|---|---|---|
| `web=auto` | ✅ | 先尝试联网，失败自动回退到离线 |
| `web=true` |   | 仅联网模式（失败时报错） |
| `web=false` |   | 仅离线模式（跳过联网） |

> 💡 **开源原则**：本 Skill 不内置任何 API Key，所有联网都通过宿主 Agent 的 WebSearch 工具完成。零依赖 = 任何 Agent 即装即用，联网能力取决于 Agent 配置。

### Step 3 · 生成 6 种风格文案（中英对照）
依据 [`references/copywriting-formulas.md`](references/copywriting-formulas.md) 的公式，每种风格产出：
- 中文版（口语化、emoji、加粗关键词）
- 英文版（适合 IG / 国外平台）

### Step 4 · 生成 AI 生图 Prompt（中英对照）
依据 [`references/image-prompts-cheatsheet.md`](references/image-prompts-cheatsheet.md)：
- **1 张最佳主图**（封面级，视觉冲击力最强）
- **2 张备用图**（不同机位 / 氛围 / 时间光线）

每个 Prompt 包含：主体描述、构图机位、光线、色调、风格锚词、画质后缀。

### Step 5 · 平台适配
针对目标平台，输出**风格微调建议**：
- 小红书：emoji 丰富 / 标题党 / 标签 15-20 个
- Instagram：英文为主 / hashtag 25-30 个 / 美学优先
- 朋友圈：单图 + 简短文案 / 九宫格统一风格
- 微博：话题词 + 短文案 / 适合互动
- 抖音 / 视频号：3-5 秒镜头脚本 + BGM 建议

详见 [`references/platforms.md`](references/platforms.md)。

### Step 6 · 输出 Markdown 方案
按 [`references/output-template.md`](references/output-template.md) 模板输出完整方案，落地到 `output/<目的地>_<平台>_<日期>.md`。

---

## 🎨 3 文案风格库（6 种）

| # | 风格 | 一句话公式 | 适用场景 |
|---|---|---|---|
| 1 | **系列打卡型** | `第N站·<景点>，<价值点>` | 城市巡游 / 多景点合集 |
| 2 | **情绪共鸣型** | `在<地点>，我终于理解了<金句>` | 单景点深度 / 治愈向 |
| 3 | **反差吸引型** | `以为<刻板印象>，直到<反差事实>` | 破圈 / 引爆话题 |
| 4 | **治愈系** | `<光线>+<静物>+<内心独白>` | 文艺 / 慢节奏 / IG 调性 |
| 5 | **探险系** | `<难度>+<极限>+<成就>` | 户外 / 川西 / 越野 |
| 6 | **极简系** | `<一句话>+<关键词>` | 高级感 / 设计师 / 极简主页 |

每种风格的详细公式 + 示例 + Prompt 关键词见 [`references/copywriting-formulas.md`](references/copywriting-formulas.md)。

---

## 🖼️ 4 生图 Prompt 体系

每个景点 × 每个风格 = 3 张 Prompt（1 主 + 2 备）。公式：

```
[主体描述] + [构图机位] + [光线] + [色调/后期] + [风格锚词] + 8K / photorealistic
```

例（乐山大佛 · 系列打卡型 · 主图）：

```
A magnificent 71-meter Leshan Giant Buddha statue carved into a cliff at the
confluence of three rivers, wide-angle low-angle shot, golden hour backlight
casting long shadows across the cliff face, lush green mountains surrounding,
river mist in foreground, high saturation cinematic color grading, epic scale
landscape photography, photorealistic, 8K UHD.
```

完整 Prompt 工程指南、备用 Prompt 改写技巧见 [`references/image-prompts-cheatsheet.md`](references/image-prompts-cheatsheet.md)。

---

## 📱 5 平台适配速查

| 平台 | 字数 | 标签数 | Emoji | 标题风格 |
|---|---|---|---|---|
| 小红书 | 500-1000 | 15-20 | 大量 | 数字 / 情绪 / 反差 / 悬念 |
| Instagram | 100-300 | 25-30 | 适量 | 简洁 / 关键词 |
| 朋友圈 | 30-100 | 0 | 少 | 短句 / 文艺 |
| 微博 | 80-200 | 3-5 话题 | 适量 | 热点 / 互动 |
| 抖音 / 视频号 | 视频 15-60s | 3-5 | 字幕 | 钩子前 3s |

详细差异与适配模板见 [`references/platforms.md`](references/platforms.md)。

---

## 📁 输出文件结构

方案落到 `output/` 目录，文件名格式：

```
output/
├── 乐山市_小红书_情绪共鸣型_2026-07-20.md       # 单目的地单平台
├── 稻城亚丁_全平台_系列打卡型_2026-07-20.md     # 单目的地多平台
└── 四川巡游_小红书_系列打卡型_2026-07-20.md    # 多目的地
```

---

## 🧪 完整方案 Markdown 结构

参见 [`references/output-template.md`](references/output-template.md)：

```
1. 目的地简述（1 段定位）
2. 5-6 个子景点详细方案（每景点含：文案 / 风格 / 图片 / Prompt / 实用信息表）
3. 6 种风格文案速览
4. 多平台适配（按用户选定平台）
5. 发布建议（封面 / 标题 / 标签 / 时间）
6. 爆款要素拆解
7. 热门趋势分析
8. 参考来源
9. AIGC 标识（合规）
```

---

## 📦 参考包（references/）

| 文件 | 内容 |
|---|---|
| [`destinations.md`](references/destinations.md) | 速查档案：8 大四川景点 + 模板 |
| [`copywriting-formulas.md`](references/copywriting-formulas.md) | 6 种文案风格公式 + 标题套路 + 互动话术 |
| [`image-prompts-cheatsheet.md`](references/image-prompts-cheatsheet.md) | AI 生图 Prompt 工程指南（中英文） |
| [`platforms.md`](references/platforms.md) | 4 平台风格差异 + 适配模板 |
| [`output-template.md`](references/output-template.md) | 完整方案 Markdown 模板 |
| [`banned-words.md`](references/banned-words.md) | 小红书违禁词清单（医疗 / 绝对化 / 功效） |

---

## 🧩 示例输出（examples/）

| 文件 | 内容 |
|---|---|
| [`乐山市_示例.md`](examples/乐山市_示例.md) | 乐山实测：6 景点 + 6 风格 + 18 Prompt |
| [`宜宾市_示例.md`](examples/宜宾市_示例.md) | 宜宾实测：8 模块完整方案 |

---

## 🚀 快速开始

### 在 Codex / Claude Code 中调用

直接对 AI 说：

```
/travel-xhs-content 目的地=稻城亚丁 平台=小红书 风格=情绪共鸣型 张数=6
```

或自然语言：

```
「帮我用 travel-xhs-content skill 生成一份九寨沟的小红书方案」
```

### 在其他 Agent 平台使用

任何能读 SKILL.md + 调 LLM 的 Agent（ChatGPT、Cursor、Cline、Continue 等）都能直接按本文件执行。本 Skill **零依赖、零配置**。

### 作为 Prompt 模板使用

复制 [`SKILL.md`](SKILL.md) + [`references/`](references/) 下任意文件，即可作为系统 Prompt 片段使用。

---

## 🤝 与其它 Skill 的关系

- **上游**：`travel-social-content`（通用版，覆盖多平台 + 复杂场景）→ 拆分出本 Skill 的小红书专精版
- **平行**：`food-social-content`（美食版）、`travel-and-food-skill`（旅游+美食融合版）
- **下游**：本 Skill 输出的 Prompt 可直接喂给任何生图工具（Midjourney / DALL·E / Stable Diffusion / 即梦 / 文心一格）

---

## ⚖️ 合规与版权

- **AIGC 标识**：输出文件末尾必须标注 `本文案由 travel-xhs-content 生成，请遵循《人工智能生成合成内容标识办法》`。
- **真实信息**：景点门票 / 季节 / 交通等可能随政策变化，发布前请用户**二次核实**。
- **原创性**：本 Skill 是 Prompt 编排层，输出的文案与 Prompt 鼓励二次创作与个人化改写。
- **不收录品牌词**：避免"第一 / 唯一 / 最"等绝对化用语，规避小红书限流。

---

## 📜 License

MIT License — 详见 [`LICENSE`](LICENSE)。

## 🙏 致谢

参考了 [`JimLiu/baoyu-skills`](https://github.com/JimLiu/baoyu-skills) 的 SKILL.md 结构、`timandjerry/xiaohongshu-ops` 的运营框架，以及小红书 / 抖音 / 微博平台公开的爆款规律。
