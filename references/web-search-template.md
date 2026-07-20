# 联网 + 自动回退 通用模板（Web Search + Auto-Fallback Template）

> 通用模板：可复用于 `travel-xhs-content` / `food-social-content` / `travel-social-content` / `travel-and-food-skill` / `aidos-content-pipeline` 等所有内容生成类 skill。
> 设计原则：优先尝试联网 → 失败静默回退 → 用户无感知。

---

## 📋 标准 SKILL.md 改造片段（复制粘贴）

### Step 2 · 搜索信息（**联网 + 自动回退**）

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

**详细联网策略**：见 [`references/web-search-strategy.md`](references/web-search-strategy.md)

#### 📴 模式 B：离线模式（LLM 内建知识 + 速查档案）

当 Agent **无 WebSearch / WebFetch 工具** 或 **联网失败**（超时/403/网络错误）时自动回退：

1. **首选**：`references/destinations.md` 速查档案（已收录景点）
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

---

## 📋 联网策略 references/web-search-strategy.md 模板

```markdown
# 联网搜索策略（WebSearch + 自动回退）

> 本文件定义本 Skill 在联网模式下的搜索词模板、调用顺序、失败回退机制。

---

## 🎯 核心原则

1. **优先尝试联网** — 默认 `web=auto`，先调用 WebSearch
2. **失败自动回退** — 任何联网失败立即回退到 LLM 知识 + 速查档案
3. **不打扰用户** — 回退静默执行，仅在用户明确要求时报告联网状态
4. **缓存复用** — 同一目的地查询结果可缓存 24 小时

---

## 🔍 搜索词模板（10 类场景）

### 1. 景点基础信息

```
{景点名} 简介 地理位置
{景点名} 门票 {当前年}
{景点名} 开放时间 旺季
{景点名} 最佳旅游季节
{景点名} 游玩时长 推荐路线
```

### 2. 交通 / 住宿

```
{城市} 高铁 飞机 交通指南
{城市} 必住酒店 住宿区域
{景点} 怎么去 自驾 公交
```

### 3. 美食 / 文化

```
{城市} 必吃美食 本地特色
{城市} 非遗 文化体验
{景点} 特色美食 推荐餐厅
```

### 4. 爆款规律

```
{目的地} 小红书 爆款笔记
{目的地} 小红书 攻略
{景点} 小红书 种草
{目的地} 必打卡 网红
```

### 5. 抖音 / 视频号

```
{景点} 抖音 热门视频
{景点} 视频号 短视频
```

### 6. 季节 / 天气

```
{城市} {当前月} 天气 穿衣
{城市} 最佳旅游时间
```

### 7. 限制 / 风险

```
{景点} 限流 预约
{景点} 安全提示
{景点} 注意事项 避坑
```

---

## 🛠️ 调用顺序（推荐）

```python
def search_destination(destination, web_mode="auto"):
    if web_mode == "false":
        return llm_knowledge(destination)
    
    if web_mode == "auto":
        # Step 1: 查速查档案
        if destination in destinations_cache:
            base = destinations_cache[destination]
        else:
            base = llm_knowledge(destination)
        
        # Step 2: 尝试联网补全
        try:
            enhanced = websearch_enhance(destination, base)
            return enhanced
        except (TimeoutError, NetworkError, PermissionError, EmptyResult):
            return base
    
    if web_mode == "true":
        return websearch_enhance(destination, {})
```

### 推荐 5 步调用

```
Step 1: WebSearch "{目的地} 简介 2026"  → 基础定位
Step 2: WebSearch "{目的地} 门票 开放时间"  → 实用信息
Step 3: WebSearch "{目的地} 小红书 爆款"  → 标题/标签
Step 4: WebSearch "{城市} 必吃 美食"  → 美食（可选）
Step 5: WebFetch "携程/小红书 URL"  → 验证（可选）
```

---

## 🚨 失败检测与回退

### 触发回退的 4 种情况

| 情况 | 检测方式 | 回退目标 |
|---|---|---|
| Agent 无 WebSearch | 检查工具注册表 | 离线模式 |
| WebSearch 超时 | timeout > 10s | 离线模式 |
| WebSearch 403 | HTTP 403 | 离线模式 |
| WebSearch 空结果 | result.length == 0 | 离线模式（标注） |

### 回退实现（Python 伪代码）

```python
class WebSearchError(Exception):
    pass

def safe_websearch(query, timeout=10):
    try:
        if not has_websearch_tool():
            raise WebSearchError("WebSearch not available")
        result = websearch(query, timeout=timeout)
        if not result or len(result.strip()) == 0:
            raise WebSearchError("Empty result")
        return result
    except Exception as e:
        raise WebSearchError(str(e))

def search_with_fallback(destination):
    try:
        info1 = safe_websearch(f"{destination} 门票 开放时间")
        info2 = safe_websearch(f"{destination} 小红书 爆款")
        return {
            "门票时间": info1,
            "爆款规律": info2,
            "联网状态": "success"
        }
    except WebSearchError:
        return {
            ...destinations_cache.get(destination, llm_knowledge(destination)),
            "联网状态": "fallback_to_offline"
        }
```

---

## 🎛️ 用户控制接口

### 调用语法

```
/{skill-name} 目的地=稻城亚丁 web=auto
/{skill-name} 目的地=稻城亚丁 web=true
/{skill-name} 目的地=稻城亚丁 web=false
```

### 隐式控制

```
"{目的地} 最新门票"        → web=auto（用户提到"最新"暗示需要实时）
"{目的地} 经典攻略"        → web=auto（兜底联网）
"{目的地}（不联网）"      → web=false
"凭你已有知识：{目的地}"  → web=false
```

---

## 📈 缓存策略

```python
cache = {
    "稻城亚丁": {
        "fetched_at": "2026-07-20T10:00",
        "ttl": 86400,
        "门票": "¥146+观光车¥120",
        "爆款规律": "..."
    }
}
```

- ✅ **缓存**：景点基础信息（变化慢）
- ✅ **缓存**：门票（变化慢）
- ⚠️ **不缓存**：热搜话题（变化快）
- ❌ **不缓存**：用户具体需求（个性化）

---

## ⚡ 性能优化

1. **批量查询**：一次 WebSearch 同时问多个问题
2. **并行调用**：多个 WebSearch 并行
3. **结果裁剪**：取前 200 字符足够
4. **超时控制**：单个查询 ≤10s，整体 Step 2 ≤30s
```

---

## 🚀 应用到其他 Skill（3 步法）

对于每个目标 skill：

### Step 1：在 SKILL.md 中替换 Step 2 段

把现有的 "搜索信息" 段替换为上面的"联网 + 自动回退"标准段。

### Step 2：在 references/ 中创建 web-search-strategy.md

把上面的 `references/web-search-strategy.md 模板` 复制到目标 skill 的 references/ 目录。

### Step 3：可选 - 在 description 中标注联网能力

在 frontmatter 的 description 中加入：
"**支持 WebSearch 实时数据**（无联网时回退到 LLM 知识）"

---

## 📋 已应用此模板的 Skill

- ✅ `travel-xhs-content` (本项目)
- ⏳ `food-social-content`（下一步）
- ⏳ `travel-social-content`（下一步）
- ⏳ `travel-and-food-skill`（下一步）
- ⏳ `aidos-content-pipeline`（下一步）

---

*版本：v1.0 | 维护：travel-xhs-content*
