# 贡献指南

欢迎贡献 `travel-xhs-content`！无论是新增景点速查档案、文案公式、还是修复 Bug，都非常感谢。

## 🎯 贡献方向

### 1. 新增景点速查档案（最欢迎）

扩展 [`references/destinations.md`](references/destinations.md)：

1. 复制 §4「自定义目的地模板」
2. 填写所有必填字段（门票 / 季节 / 交通 / 爆款关键词）
3. **AI 主图 Prompt 必填**（参考乐山 / 宜宾示例）
4. 提 PR，标题：`feat(destinations): add <城市名>`

### 2. 优化文案公式

扩展 [`references/copywriting-formulas.md`](references/copywriting-formulas.md)：

- 新增文案风格（目前在 §1-§6）
- 新增标题公式（§「通用标题公式」）
- 新增互动话术（§「互动话术模板库」）
- 提 PR，标题：`docs(copywriting): add <新风格名>`

### 3. 优化 AI 生图 Prompt

扩展 [`references/image-prompts-cheatsheet.md`](references/image-prompts-cheatsheet.md)：

- 新增工具后缀（Midjourney v7 / DALL·E 4 等）
- 新增风格锚词（国风 / 赛博朋克 / 极简等）
- 提 PR，标题：`docs(image-prompts): add <工具名>`

### 4. 修复 Bug / 改进文案

任何 `SKILL.md` 或 references 中的错误、改进建议，欢迎 PR。

## 📝 PR 规范

1. **Fork** 本仓库
2. **创建分支**：`git checkout -b feat/your-feature`
3. **提交**：`git commit -m "feat: 简短描述"`
4. **推送**：`git push origin feat/your-feature`
5. **创建 PR**：详细描述改动内容与原因

## 🎨 文案风格要求

- **口语化**：像跟朋友聊天，不像论文
- **emoji 适量**：每段 1-3 个，不堆砌
- **真实信息优先**：尽量给具体数字 + 标注「仅供参考」
- **AIGC 标识**：所有示例文件末尾加标识

## ⚖️ 合规要求

- 不得包含违禁词（见 `references/banned-words.md`）
- 不得包含未经证实的「第一 / 最 / 唯一」表述
- 涉及门票 / 价格的，必须标注「仅供参考，以官方为准」

## 🧪 自测

提交前请跑一遍：

```bash
# 1. 用你的 Skill 改动生成 1 份示例
# 2. 检查 9 个模块是否齐全（对照 references/output-template.md）
# 3. 检查违禁词（人工或脚本）
# 4. 检查中英文 Prompt 完整性
# 5. 把示例放到 examples/ 下（如果新增景点）
```

## 📬 联系方式

- Issues：GitHub Issues
- Discussions：GitHub Discussions
- 邮件：tbd（项目主页补充）

---

感谢你的贡献！🌸
