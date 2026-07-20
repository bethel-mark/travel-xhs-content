# AI 生图 Prompt 工程指南

> 本文件定义 AI 生图 Prompt 的标准结构、必备元素、改写技巧。
> 适用工具：Midjourney / DALL·E 3 / Stable Diffusion / 即梦 / 文心一格 / Adobe Firefly。

---

## 📐 公式（5 段式）

```
[主体描述 30%] + [构图机位 20%] + [光线 20%] + [色调/后期 20%] + [风格锚词 + 画质 10%]
```

### 1. 主体描述（What）

明确**景致 / 人物 / 氛围**三要素之一或组合：

| 类型 | 关键词 |
|---|---|
| 自然景观 | 雪山 / 湖泊 / 峡谷 / 森林 / 草原 / 海滩 / 瀑布 |
| 建筑人文 | 古镇 / 寺庙 / 街巷 / 夜景 / 城市天际线 |
| 美食特写 | 俯拍 / 45 度 / 蒸汽 / 餐具 / 摆盘 |
| 人物场景 | 旅人背影 / 当地人 / 手部特写 / 服饰 |

**技巧**：
- 用具体数字代替模糊："71-meter Buddha" 比 "giant Buddha" 更精准
- 用地理标识锚定："Jiuzhaigou Valley style" 比 "colorful lake" 更有特征
- 用氛围形容词："serene / mystical / majestic" 比 "nice / beautiful" 更有画面感

### 2. 构图机位（How）

| 元素 | 选项 |
|---|---|
| 视角 | bird's-eye / high-angle / eye-level / low-angle / wide-angle / close-up |
| 焦段 | wide-angle 16-35mm / standard 50mm / telephoto 70-200mm |
| 构图 | rule of thirds / leading lines / centered / frame within frame |
| 主体位置 | foreground / midground / background |

**机位建议**：
- 雪山 / 大场景：`wide-angle, low-angle shot` 显气势
- 美食：`45-degree, shallow depth of field` 显质感
- 古镇：`eye-level, leading lines` 显人文
- 湖泊倒影：`low-angle, mirror reflection` 显意境

### 3. 光线（When）

| 光线 | 关键词 | 适用 |
|---|---|---|
| 黄金时刻 | golden hour / warm light | 全场景（首选） |
| 蓝调时刻 | blue hour / twilight | 夜景 / 城市 |
| 阴柔光 | overcast / soft diffused | 古镇 / 街巷 |
| 强烈阳光 | harsh midday sun | 沙漠 / 高原 |
| 霓虹 | neon / artificial | 夜市 / 城市夜景 |
| 雾气 | misty / foggy / haze | 山景 / 水墨 |

**黄金法则**：70% 的出图用 `golden hour` 或 `soft diffused`，成功率最高。

### 4. 色调 / 后期（Style）

| 风格 | 关键词 |
|---|---|
| 高饱和写实 | high saturation, vibrant colors, cinematic |
| 胶片复古 | film grain, Kodak Portra, Fujifilm, vintage |
| 清新日系 | soft pastel, light and airy, low contrast |
| 高级灰 | muted colors, low saturation, minimalist |
| 戏剧电影 | dramatic lighting, chiaroscuro, moody |
| 国风水墨 | Chinese ink painting, traditional, misty mountain |

### 5. 风格锚词 + 画质（How）

**风格锚词**（决定整体调性）：
- `photorealistic` / `documentary photography`
- `cinematic film still`
- `travel photography` / `National Geographic style`
- `watercolor illustration` / `digital art`

**画质后缀**（必备）：
- `8K UHD` / `high resolution`
- `sharp focus` / `crisp details`
- `professional photography`
- `masterpiece, best quality`（SD 风格）

---

## 🎯 1 主 + 2 备 Prompt 策略

每个景点每个风格 = **1 主图 + 2 备用图**，共 3 张。

### 主图（封面级）

- **视觉冲击力最强**
- 通常为**黄金时刻广角**或**戏剧化机位**
- 用作小红书首图 / IG 主推
- Prompt 长度约 80-120 词

### 备用图 1（机位变体）

- 改换**机位 / 焦段**：例如主图是广角，备用 1 改特写或中景
- 改换**时间**：例如主图黄昏，备用 1 改为清晨 / 蓝调
- 改换**主体**：例如主图大场景，备用 1 改为局部细节

### 备用图 2（氛围变体）

- 改换**色调**：例如主图高饱和，备用 2 改胶片或水墨
- 改换**风格**：例如主图写实，备用 2 改插画或电影感
- 改换**叙事视角**：例如主图无人，备用 2 加入人物剪影

---

## 📝 6 种风格对应的 Prompt 改写关键词

### 系列打卡型

- 主图：`wide-angle, low-angle, golden hour, high saturation, epic scale`
- 备用 1：`eye-level, leading lines, soft light, warm tones`
- 备用 2：`aerial view, rule of thirds, cinematic color grading`

### 情绪共鸣型

- 主图：`close-up, golden hour, shallow depth of field, soft bokeh`
- 备用 1：`wide-angle, misty morning, low contrast, serene atmosphere`
- 备用 2：`eye-level, film grain, Kodak Portra 400, melancholic tones`

### 反差吸引型

- 主图：`wide-angle, dramatic lighting, high saturation, eye-catching`
- 备用 1：`low-angle, blue hour, cinematic, moody contrast`
- 备用 2：`aerial view, hyper-realistic, vibrant colors, sharp details`

### 治愈系

- 主图：`soft natural light, pastel colors, shallow depth of field, dreamy bokeh`
- 备用 1：`misty morning, low contrast, Fujifilm Pro 400H, film aesthetic`
- 备用 2：`golden hour, warm tones, film grain, vintage film look`

### 探险系

- 主图：`wide-angle, harsh light, dramatic sky, vivid colors, epic scale`
- 备用 1：`eye-level, rule of thirds, golden hour, lens flare`
- 备用 2：`aerial view, telephoto compression, National Geographic style`

### 极简系

- 主图：`centered composition, neutral background, minimalist, muted colors`
- 备用 1：`eye-level, rule of thirds, soft light, monochrome`
- 备用 2：`close-up, shallow depth of field, monochrome, fine art photography`

---

## 🔧 改写 Prompt 的 8 个技巧

1. **加具体数字**：`giant Buddha` → `71-meter Buddha statue`
2. **加地理锚词**：`beautiful lake` → `Jiuzhaigou Valley style turquoise lake`
3. **加时间词**：`at sunset` → `at golden hour, 30 minutes before sunset`
4. **加机位词**：`photograph` → `low-angle wide-angle shot from 50 meters away`
5. **加光线词**：`with light` → `with soft diffused golden backlight`
6. **加色调词**：`colorful` → `vibrant high saturation cinematic color grading`
7. **加画质词**：末尾追加 `8K UHD, sharp focus, professional photography`
8. **加风格锚词**：`in the style of National Geographic travel photography`

---

## ❌ 常见错误

| 错误 | 正确 |
|---|---|
| "Beautiful scenery" | "Emerald lake surrounded by snow-capped peaks, mirror reflection" |
| "Nice photo" | "Photorealistic travel photography, golden hour, 8K UHD" |
| "Chinese food" | "Sichuan hotpot with bubbling red broth, steam rising, chopsticks lifting ingredients" |
| "Ancient town" | "600-year-old water town with white-washed walls, black tile roofs, stone bridges, lanterns reflecting on canal" |
| 模糊形容词堆砌 | 用具体场景 + 数据 + 机位 + 光线 |

---

## 🇨🇳 中文 Prompt 改写要点

中文 Prompt 也可被国内工具（文心一格 / 即梦）接受，建议结构：

```
[主体]，[机位]，[光线]，[色调]，[风格]
例：乐山大佛特写，仰拍，黄金时刻光线，胶片色调，国风摄影
```

但**英文 Prompt 通常效果更好**（模型训练数据以英文为主），本 Skill 默认输出英文 Prompt + 中文翻译版。

---

## 🎨 画质后缀速查

| 工具 | 推荐后缀 |
|---|---|
| Midjourney | `--ar 4:5 --v 6 --q 2 --style raw` |
| DALL·E 3 | 自然语言（无需后缀） |
| Stable Diffusion | `masterpiece, best quality, ultra-detailed, 8K` |
| 即梦 | 自然语言 + 风格标签 |
| Adobe Firefly | 自然语言 + 风格预设 |

---

*版本：v1.0 | 维护：travel-xhs-content*
