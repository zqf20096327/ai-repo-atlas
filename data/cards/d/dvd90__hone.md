# dvd90/hone

⭐ 5 · Swift · MIT · 推送 2026-12-09 · [GitHub](https://github.com/dvd90/hone) · 个人维护

**macOS 应用：改进提示词并对选中文本执行 AI 文本操作**

原生 macOS 应用，全局热键（⌃⌥Space）对任意应用中选中的文本执行文本操作：Rewrite、Proofread、Summarize、Translate 等内置动作与自定义动作。Improve Prompt 功能基于 Anthropic/OpenAI 公开的提示工程指南构建元提示，改写前打分、诊断问题、列出假设。通过官方 CLI（Claude Code/Codex/Gemini）复用已有订阅，或填 Anthropic / OpenAI 兼容 API key；无后端、无遥测，密钥存于 macOS Keychain。需 macOS 14+，提供 DMG 安装包或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局热键对任意应用选中文本执行改写/校对/翻译等动作，可原位替换或复制
- Improve Prompt：前后打分、诊断说明、假设列表，支持按目标模型（Claude/GPT/编码 agent）定制
- 订阅模式经官方 CLI 无头运行，隔离调用（无工具/无 MCP/无会话文件）
- 支持 Profile、附加文件与 Obsidian vault 笔记作为上下文

## 适用场景

- 写完提示词后一键改进并按目标模型重写
- 在任意应用中对选中文本快速翻译、总结、润色
- 复用已有的 Claude/ChatGPT/Gemini 订阅而无需另付 API 费用

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L6: **A native macOS app that turns rough prompts into great ones and runs AI text actions on any text you select, using
> L13: - 🔌 **Bring your own AI**: Claude, ChatGPT or Gemini **subscriptions** through their official CLIs, or an Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "dvd90/hone 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-03 3 → 2026-12-11 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5b4f4df121ce` · [字段定义](../../DATASET.md)*
