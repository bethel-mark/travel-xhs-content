# 联网搜索策略（WebSearch + 自动回退）

> 本文件定义 `travel-xhs-content` Skill 在联网模式下的搜索词模板、调用顺序、失败回退机制。
> 适用 Agent：Codex（WebSearch）/ Claude Code（WebSearch）/ Cursor / Continue 等支持 WebSearch 的 Agent。

---

## 🎯 核心原则

1. **优先尝试联网** — 默认 `web=auto`，先调用 WebSearch
2. **失败自动回退** — 任何联网失败立即回退到 LLM 知识 + 速查档案
3. **不打扰用户** — 回退静默执行，仅在用户明确要求时报告联网状态
4. **缓存复用** — 同一目的地查询结果可缓存 24 小时（由 Agent 实现）

---

## 📊 信息优先级矩阵

```
优先级 │ 信息类型          │ 联网首选     │ 离线兜底
───────┼──────────────────┼─────────────┼─────────────
  P0   │ 景点基础信息      │ WebSearch   │ destinations.md
  P1   │ 门票 / 开放时间   │ WebSearch   │ destinations.md
  P1   │ 最佳季节          │ WebSearch   │ destinations.md
  P2   │ 必吃 / 体验       │ WebSearch   │ LLM 知识
  P2   │ 交通 / 住宿       │ WebSearch   │ LLM 知识
  P3   │ 爆款文案规律      │ WebSearch   │ copywriting-formulas.md
  P3   │ 热门标签          │ WebSearch   │ copywriting-formulas.md
  P4   │ 实时热门话题      │ WebSearch   │ (无兜底)
```

---

## 🔍 搜索词模板（10 类场景）

### 1. 景点基础信息

```
{景点名} 简介 地理位置
{景点名} 门票 2026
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

### 4. 小红书爆款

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
{城市} vlog 推荐
```

### 6. 微博 / 公众号

```
{目的地} 微博 热门话题
{景点} 公众号 攻略
```

### 7. 携程 / 大众点评

```
{景点} 携程 攻略
{景点} 大众点评 评分
{景点} TripAdvisor 评论
```

### 8. 季节 / 天气

```
{城市} {当前月} 天气 穿衣
{城市} 最佳旅游时间
```

### 9. 限制 / 风险

```
{景点} 限流 预约
{景点} 安全提示 高反
{景点} 注意事项 避坑
```

### 10. 标签 / 关键词

```
{目的地} 小红书 热门话题
{景点} 抖音 hashtag
{城市} 微博 热搜
```

---

## 🛠️ 调用顺序（推荐）

```python
# 伪代码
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
            # 静默回退
            return base
    
    if web_mode == "true":
        # 强制联网，失败报错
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
    """联网搜索失败"""
    pass

def safe_websearch(query, timeout=10):
    """带超时和异常的联网搜索"""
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
    """联网 + 自动回退"""
    try:
        info1 = safe_websearch(f"{destination} 门票 开放时间")
        info2 = safe_websearch(f"{destination} 小红书 爆款")
        return {
            "门票时间": info1,
            "爆款规律": info2,
            "联网状态": "success"
        }
    except WebSearchError:
        # 自动回退
        return {
            ...destinations_cache.get(destination, llm_knowledge(destination)),
            "联网状态": "fallback_to_offline"
        }
```

---

## 🎛️ 用户控制接口

### 调用语法

```
/travel-xhs-content 目的地=稻城亚丁 web=auto
/travel-xhs-content 目的地=稻城亚丁 web=true
/travel-xhs-content 目的地=稻城亚丁 web=false
```

### 隐式控制

```
"稻城亚丁最新门票"        → web=auto（用户提到"最新"暗示需要实时）
"稻城亚丁经典攻略"        → web=auto（兜底联网）
"稻城亚丁（不联网）"      → web=false（用户明确要求离线）
"凭你已有知识：稻城亚丁"  → web=false（用户明确要求离线）
```

---

## 📈 缓存策略

### 推荐缓存结构

```python
cache = {
    "稻城亚丁": {
        "fetched_at": "2026-07-20T10:00",
        "ttl": 86400,  # 24 小时
        "门票": "¥146+观光车¥120",
        "爆款规律": "..."
    }
}
```

### 缓存规则

- ✅ **缓存**：景点基础信息（变化慢）
- ✅ **缓存**：门票（变化慢）
- ⚠️ **不缓存**：热搜话题（变化快）
- ⚠️ **不缓存**：实时天气（变化极快）
- ❌ **不缓存**：用户具体需求（个性化）

---

## 🌍 多语言搜索

```
中文目的地:    "{城市} 攻略 2026 小红书"
英文目的地:    "{City} travel guide 2026"
日文目的地:    "{都市} 観光 2026"
```

对于英文版 references/，搜索词模板见 [`../references-en/web-search-strategy-en.md`](../references-en/web-search-strategy-en.md)（待补充）。

---

## ⚡ 性能优化

1. **批量查询**：一次 WebSearch 同时问多个问题（如果 Agent 支持）
2. **并行调用**：多个 WebSearch 并行（如果 Agent 支持）
3. **结果裁剪**：取前 200 字符足够，不要全文返回
4. **超时控制**：单个查询 ≤10s，整体 Step 2 ≤30s

---

## 🧪 测试场景

| 场景 | 期望行为 |
|---|---|
| Agent 有 WebSearch + 用户问"稻城亚丁 2026 门票" | 联网返回最新门票 |
| Agent 无 WebSearch | 自动用 destinations.md 速查档案 |
| Agent 有 WebSearch 但网络断开 | 超时报错，自动回退离线 |
| 用户说"凭你的知识" | 跳过联网，直接用 LLM 知识 |
| 用户说"稻城亚丁"（默认） | auto：先尝试联网 |

---

## 📋 与其他 Skill 的统一

本策略是通用模板，可应用于：

- ✅ travel-xhs-content（本 Skill）
- ✅ food-social-content
- ✅ travel-social-content
- ✅ travel-and-food-skill
- ✅ aidos-content-pipeline
- ⚠️ baoyu-* 系列（图片生成类，联网价值有限，可选）

统一模板见项目根目录的 `web-search-template.md`（待建立）。

---

*版本：v1.0 | 维护：travel-xhs-content*
