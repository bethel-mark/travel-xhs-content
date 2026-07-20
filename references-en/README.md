# English References · 国际化参考包

> This directory contains English versions of the skill's reference materials.
> It targets overseas users who want to use the Xiaohongshu (RED) Travel Content skill with English captions.

---

## 📁 Files

| File | Purpose | Status |
|---|---|---|
| `README.md` | This file | ✅ |
| `web-search-strategy-en.md` | English web search strategies for overseas destinations | ✅ |
| `platforms-en.md` | Cross-platform adaptation (Instagram, Twitter, TikTok, etc.) | ✅ |

---

## 🌍 Internationalization Strategy

### Target Users

- Overseas Chinese (华侨) operating Xiaohongshu accounts
- English-speaking travel content creators
- Marketing teams targeting Chinese outbound tourism
- Travel agencies creating bilingual content

### Language Strategy

| Component | Language |
|---|---|
| SKILL.md | Bilingual (Chinese primary, English supported) |
| references/ | Chinese (primary, comprehensive) |
| references-en/ | English (focused, key references) |
| examples/ | Chinese (with English captions in IG examples) |
| README.md | Bilingual (Chinese + English) |

---

## 🔧 How to Use

```bash
# In an English-speaking Agent (e.g., Claude Code, Cursor)
# Load both references/ and references-en/
# Agent will use Chinese references for destinations in China
# and English references for overseas destinations
```

### Suggested Workflow

1. **Destination in China**: Use `references/destinations.md` (Chinese knowledge)
2. **Overseas destination**: Use `references-en/` (English knowledge)
3. **Bilingual output**: Always generate both Chinese and English captions

---

## 📝 Contribution

Want to add more English content? PRs welcome:

- Translate existing `references/*.md` files
- Add new English-only references (e.g., Western destinations)
- Improve bilingual examples

---

*Version: v1.0 | Maintainer: travel-xhs-content*
