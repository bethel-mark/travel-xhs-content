# Web Search Strategy (English)

> English version of the web search strategy for overseas destinations.

---

## 🎯 Core Principles

1. **Try web first** — Default `web=auto`, attempt WebSearch first
2. **Auto-fallback** — On any failure, fall back to LLM knowledge
3. **No user interruption** — Silent fallback unless user asks
4. **Cache reuse** — Cache results for 24 hours

---

## 🔍 Search Query Templates (English)

### 1. Attraction Info

```
{Attraction} ticket price 2026
{Attraction} opening hours
{Attraction} best time to visit
{City} top attractions 2026
```

### 2. Travel Logistics

```
{City} transportation guide
{City} best hotels
{Attraction} how to get there
```

### 3. Food & Culture

```
{City} best local food
{City} cultural experiences
{Country} travel tips
```

### 4. Viral Content (Social Media)

```
{Destination} Instagram viral posts
{Destination} TikTok trending
{City} travel reel ideas
```

### 5. Weather & Season

```
{City} weather {Month} 2026
{Country} best season to visit
```

---

## 🛠️ Call Sequence

```python
def search_destination(destination, web_mode="auto"):
    if web_mode == "false":
        return llm_knowledge_en(destination)

    if web_mode == "auto":
        # Step 1: Try web search
        try:
            result = websearch(f"{destination} travel guide 2026", timeout=10)
            return enrich_with_web(destination, result)
        except (TimeoutError, NetworkError):
            # Auto-fallback to LLM knowledge
            return llm_knowledge_en(destination)

    if web_mode == "true":
        # Force web, error on failure
        return websearch_enhance(destination)
```

---

## 🚨 Fallback Conditions

| Condition | Detection | Fallback Target |
|---|---|---|
| No WebSearch tool | Check tool registry | Offline mode |
| WebSearch timeout | timeout > 10s | Offline mode |
| WebSearch 403 | HTTP 403 | Offline mode |
| WebSearch empty | result.length == 0 | Offline mode (noted) |

---

## 🎛️ User Control

```
web=auto    → Try web first, fallback if fails (default)
web=true    → Web only (error if fails)
web=false   → Offline only (skip web)
```

---

## 🌍 Multi-Language Search

```
English:    "{City} travel guide 2026"
Chinese:    "{城市} 攻略 2026"
Japanese:   "{都市} 観光 2026"
Korean:     "{도시} 여행 2026"
Spanish:    "{Ciudad} guía de viaje 2026"
```

---

## 📈 Cache Strategy

```python
cache = {
    "Tokyo": {
        "fetched_at": "2026-07-20T10:00",
        "ttl": 86400,  # 24 hours
        "data": {...}
    }
}
```

- ✅ Cache: Attraction info (changes slowly)
- ✅ Cache: Tickets (changes slowly)
- ⚠️ Don't cache: Trending topics (changes fast)
- ⚠️ Don't cache: Real-time weather
- ❌ Don't cache: User-specific requests

---

## ⚡ Performance Optimization

1. **Batch queries**: Multiple questions in one WebSearch if supported
2. **Parallel calls**: Parallel WebSearch if supported
3. **Result trimming**: First 200 chars sufficient
4. **Timeout control**: ≤10s per query, ≤30s total per Step 2

---

*Version: v1.0 | Maintainer: travel-xhs-content*
