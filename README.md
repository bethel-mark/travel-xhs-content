<div align="center">

# 🌸 Travel XHS Content

**小红书旅游内容生成 Skill · GitHub 开源版**

> 给一个景点名，输出一份可直接发的小红书 / Instagram / 朋友圈 / 微博内容方案

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](SKILL.md)
[![Platforms](https://img.shields.io/badge/platforms-5-green.svg)](#-5-平台适配)
[![Dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen.svg)](#-零依赖零配置)

[English](#english) · [中文](#中文)

</div>

---

## 中文

### ✨ 这是什么？

`travel-xhs-content` 是一个**零依赖、零配置**的 Skill（提示词工程包），专为**小红书旅游内容创作者**打造。输入景点或城市名，自动生成：

- 📝 **6 种风格文案**（系列打卡 / 情绪共鸣 / 反差吸引 / 治愈系 / 探险系 / 极简系）
- 🖼️ **每个风格 3 张 AI 生图 Prompt**（1 主图 + 2 备用，含中英对照）
- 🏷️ **15-20 个热门标签**
- 📱 **跨平台适配**（小红书 / Instagram / 朋友圈 / 微博 / 抖音）
- 💡 **发布时间 + 互动话术 + 爆款要素拆解**
- 🌐 **联网搜索实时爆款**（无联网时自动回退离线模式）

### 🌟 核心亮点（Why Travel-XHS-Content？）

```
   ┌──────────────────────────────────────────────────────────┐
   │                                                          │
   │   🌸 小红书专精 · 中英双语 · 联网智能 · 零依赖          │
   │                                                          │
   │   · 6 种爆款风格（不是 1-2 种的浅度方案）                 │
   │   · 每个风格 1 主 + 2 备 AI Prompt（共 3 张）             │
   │   · 38 个真实景点速查档案（含 AI Prompt）               │
   │   · 联网 + 自动回退（4 种失败检测）                      │
   │   · 5 平台同步发布适配 + 60-90s 完整视频脚本            │
   │   · 国际化 references-en/（IG / TikTok 海外用户）        │
   │   · 内置违禁词清单（自动规避限流）                        │
   │   · MIT License（自由商用）                               │
   │                                                          │
   └──────────────────────────────────────────────────────────┘
```

### 🎯 核心能力（6 大）

| 能力 | 说明 |
|---|---|
| 🔍 **智能搜索** | 优先 WebSearch 查实时爆款，无联网自动回退 LLM 知识 + 速查档案 |
| ✍️ **多风格文案** | 6 种爆款公式（中英双语），可单选 / 多选 / 全选 |
| 🖼️ **AI 生图 Prompt** | 中英文 1 主 + 2 备，适配 Midjourney / DALL·E / SD / 即梦 |
| 📱 **跨平台输出** | 一份内容同时适配 5 平台 + 完整视频脚本 |
| ⚖️ **合规安全** | 内置违禁词清单 + AIGC 标识 + 真实信息标注 |
| 🌍 **国际化** | references-en/ 完整英文版，覆盖 IG / TikTok 海外用户 |

### 🚀 典型使用场景（Use Cases）

| 场景 | 典型用户 | 痛点 | 我们的方案 |
|---|---|---|---|
| 🏔️ **周末游攻略** | 一二线城市白领 | 时间紧，需要快速出稿 | 30 分钟生成完整攻略 |
| 🎒 **3 天 2 夜路线** | 学生 / 穷游党 | 预算有限，怕踩雷 | 人均花费 + 避坑提醒 |
| ✈️ **出境游运营** | 旅游博主 | 多语言内容难做 | 中英双语 + 5 平台 |
| 🛍️ **本地探店** | 本地号运营 | 同质化严重 | 6 风格差异化 |
| 📱 **MCN 内容矩阵** | 机构运营 | 批量生产成本高 | 一键出完整方案 |
| 🎬 **视频脚本** | 抖音博主 | 视频脚本没思路 | 60s/90s 完整脚本 + BGM |

### 👥 适合谁用？

- ✅ **小红书博主**：日更账号、个人 IP、旅游博主
- ✅ **MCN 机构**：批量生产内容、多账号矩阵
- ✅ **旅游从业者**：旅行社、酒店、景区运营
- ✅ **海外华人**：华侨 IG / TikTok 跨境内容创作
- ✅ **AI 工具爱好者**：喜欢 prompt engineering / LLM 自动化
- ✅ **品牌营销**：景区推广、地方文旅项目

### 🚫 不适合谁？

- ❌ 想要 100% 人工原创内容（AI 输出建议人工微调）
- ❌ 不接受联网功能（可设 `web=false` 强制离线）
- ❌ 不会用任何 LLM Agent（需要基础 prompt 操作能力）

### 🚀 3 步上手

```bash
# 1. 克隆仓库
git clone https://github.com/bethel-mark/travel-xhs-content.git
cd travel-xhs-content

# 2. 在你的 Agent 中加载 SKILL.md
# Codex / Claude Code / Cursor / Cline 等都支持 SKILL.md 自动加载

# 3. 调用 Skill
"帮我用 travel-xhs-content 生成一份稻城亚丁的小红书方案"
```

### 📦 项目结构

```
travel-xhs-content/
├── SKILL.md                           # 主入口：核心能力 + 工作流
├── README.md                          # 本文件
├── LICENSE                            # MIT License
├── references/                        # 参考包（5 个 .md）
│   ├── copywriting-formulas.md        # 6 种文案风格公式
│   ├── image-prompts-cheatsheet.md    # AI 生图 Prompt 工程指南
│   ├── platforms.md                   # 5 平台风格差异
│   ├── output-template.md             # 完整方案 Markdown 模板
│   ├── banned-words.md                # 小红书违禁词清单
│   └── destinations.md                # 景点速查档案
└── examples/                          # 示例输出
    ├── README.md
    ├── 乐山市_示例.md                 # 乐山实测：6 景点 × 6 风格
    └── 宜宾市_示例.md                 # 宜宾实测：完整方案
```

### 🎨 6 种文案风格

| # | 风格 | 公式 | 适用 |
|---|---|---|---|
| 1 | **系列打卡型** | `第N站·<景点>，<价值点>` | 城市巡游 / 多景点合集 |
| 2 | **情绪共鸣型** | `在<地点>，我终于理解了<金句>` | 单景点深度 / 治愈 |
| 3 | **反差吸引型** | `以为<刻板印象>，直到<反差事实>` | 破圈 / 引爆话题 |
| 4 | **治愈系** | `<光线>+<静物>+<内心独白>` | 文艺 / IG 调性 |
| 5 | **探险系** | `<难度>+<极限>+<成就>` | 户外 / 川西 / 越野 |
| 6 | **极简系** | `<一句话>+<关键词>` | 高级感 / 极简主页 |

### 📱 5 平台适配

| 平台 | 字数 | 标签数 | 适配重点 |
|---|---|---|---|
| **小红书** | 500-1000 | 15-20 | emoji 丰富 / 口语化 / 强互动 |
| **Instagram** | 100-300 | 25-30 | 英文 caption / 美学优先 |
| **朋友圈** | 30-100 | 0 | 极简 / 真实 / 个人化 |
| **微博** | 80-200 | 3-5 话题 | 蹭热度 / 引导转发 |
| **抖音 / 视频号** | 视频 15-60s | 3-5 | 前 3 秒钩子 / BGM |

### 🖼️ AI 生图 Prompt 公式

```
[主体描述 30%] + [构图机位 20%] + [光线 20%] + [色调/后期 20%] + [风格锚词 + 画质 10%]
```

**示例（乐山大佛 · 系列打卡型 · 主图）**：

```
A magnificent 71-meter Leshan Giant Buddha statue carved into a cliff
at the confluence of three rivers, wide-angle low-angle shot, golden
hour backlight casting long shadows across the cliff face, lush green
mountains surrounding, river mist in foreground, high saturation
cinematic color grading, epic scale landscape photography,
photorealistic, 8K UHD.
```

详细 Prompt 工程指南见 [`references/image-prompts-cheatsheet.md`](references/image-prompts-cheatsheet.md)。

### 🧪 示例

完整输出示例见 [`examples/`](examples/)：

- **乐山市**：[`examples/乐山市_示例.md`](examples/乐山市_示例.md)
- **宜宾市**：[`examples/宜宾市_示例.md`](examples/宜宾市_示例.md)

### 🤝 与其它 Skill 的关系

| Skill | 关系 | 用途 |
|---|---|---|
| [`travel-social-content`](https://github.com/travel-xhs-content/travel-social-content) | 上游（通用版） | 覆盖多平台 + 复杂场景 |
| [`food-social-content`](https://github.com/travel-xhs-content/food-social-content) | 平行 | 美食版 |
| [`travel-and-food-skill`](https://github.com/travel-xhs-content/travel-and-food-skill) | 平行 | 旅游 + 美食融合版 |
| **`travel-xhs-content`** | **本项目** | **小红书专精版** |

### ⚖️ 合规与版权

- ✅ **MIT License** — 自由使用、修改、商用
- ⚠️ **AIGC 标识** — 输出文件末尾自动标注，符合《人工智能生成合成内容标识办法》
- ⚠️ **真实信息** — 景点门票 / 季节 / 交通等可能随政策变化，发布前请用户二次核实
- ❌ **不收录品牌词** — 避免「第一 / 唯一 / 最」等绝对化用语，规避小红书限流

### 🤝 贡献

欢迎贡献新的：

- 景点速查档案（提 PR 到 `references/destinations.md`）
- 文案公式（提 PR 到 `references/copywriting-formulas.md`）
- AI 生图 Prompt 案例（提 PR 到 `examples/`）
- 翻译英文版（i18n）

详见 [`CONTRIBUTING.md`](CONTRIBUTING.md)（待补充）。

### 📜 License

[MIT License](LICENSE) © 2026 travel-xhs-content Contributors

### 🙏 致谢

- [`JimLiu/baoyu-skills`](https://github.com/JimLiu/baoyu-skills) — SKILL.md 结构参考
- [`timandjerry/xiaohongshu-ops`](https://github.com/timandjerry/xiaohongshu-ops) — 小红书运营框架参考
- 小红书 / 抖音 / 微博平台公开的爆款规律

---

## English

### ✨ What is this?

`travel-xhs-content` is a **zero-dependency, zero-config** Skill (prompt engineering package) for **Xiaohongshu (Little Red Book) travel content creators**. Given a scenic spot or city, it auto-generates:

- 📝 **6 copy styles** (Series check-in / Emotional resonance / Reverse psychology / Healing / Adventure / Minimalist)
- 🖼️ **3 AI image prompts per style** (1 hero + 2 alternates, bilingual)
- 🏷️ **15-20 trending hashtags**
- 📱 **Cross-platform adaptation** (XHS / Instagram / WeChat Moments / Weibo / Douyin)
- 💡 **Posting time + engagement hooks + viral element breakdown**

### 🎯 Core Capabilities

| Feature | Description |
|---|---|
| 🔍 **Smart Search** | Uses host LLM's pre-trained knowledge (no external API) |
| ✍️ **Multi-style Copy** | 6 viral formulas, single/multi/full selection |
| 🖼️ **AI Image Prompts** | Bilingual, 1 hero + 2 alternates, Midjourney / DALL·E / SD / Jimeng ready |
| 📱 **Cross-platform Output** | Same content adapted to 5 major social platforms |
| ⚖️ **Compliance Safe** | Built-in banned words list, auto-avoid throttling risks |

### 🚀 Quick Start

```bash
git clone https://github.com/travel-xhs-content/travel-xhs-content.git
cd travel-xhs-content
# Load SKILL.md into your Agent (Codex / Claude Code / Cursor / Cline)
"Generate a Xiaohongshu post for Daocheng Yading using travel-xhs-content"
```

### 📦 Project Structure

```
travel-xhs-content/
├── SKILL.md                           # Main entry: capabilities + workflow
├── README.md                          # This file
├── LICENSE                            # MIT License
├── references/                        # 5 reference docs
│   ├── copywriting-formulas.md        # 6 copy style formulas
│   ├── image-prompts-cheatsheet.md    # AI image prompt engineering
│   ├── platforms.md                   # 5-platform style differences
│   ├── output-template.md             # Full plan Markdown template
│   ├── banned-words.md                # XHS banned words list
│   └── destinations.md                # Scenic spot reference archive
└── examples/                          # Sample outputs
    ├── README.md
    ├── 乐山市_示例.md                 # Leshan: 6 spots × 6 styles
    └── 宜宾市_示例.md                 # Yibin: complete plan
```

### 📜 License

[MIT License](LICENSE)

---

<div align="center">

Made with ❤️ for the Xiaohongshu travel creator community

</div>
