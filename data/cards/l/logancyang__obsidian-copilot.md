# logancyang/obsidian-copilot

⭐ 8,151 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/logancyang/obsidian-copilot) · [官网](https://www.obsidiancopilot.com) · 组织维护

**在 Obsidian 中运行 OpenCode/Claude Code/Codex 等 agent 的插件**

Obsidian 的 AI 插件，将 agent 集成到笔记库中执行研究、写作与知识工作。Copilot Chat 可检查笔记、调用工具、创建文件并跨多轮执行，权限由用户控制；支持 Projects（可复用上下文与聊天历史）、跨 agent 共享 Skills、Commands、Quick Ask 等机制。插件前端开源，无许可证时可用自有 API key、本地模型或已有 agent 账号；托管模型与云端工具需付费计划，其后端闭源。Agent 为桌面功能，移动端保留 Quick Chat 等轻量功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Copilot Chat 支持检查笔记、调用工具、创建文件的多轮 agent 执行
- 支持托管模型、BYOK（密钥存于本机 Keychain）与本地模型三种接入方式
- Skills 在 OpenCode/Claude Code/Codex 之间共享，含 Obsidian Markdown/Bases/Canvas 内置技能
- 本地 Miyo 搜索索引保留在用户设备上

## 适用场景

- 让 agent 基于我的笔记库做研究并整理成关联笔记
- 在写作流程中用 Quick Ask 对选中文本提问并替换/插入
- 用已有 Claude/ChatGPT 订阅或 API key 免费使用插件功能
- 为不同任务建立独立 Project，共享指令与聊天历史

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9:  Copilot V4 brings OpenCode, Claude Code, and Codex into Obsidian for research, writing, and knowledge work.
> L24: **Copilot Chat** is the main Copilot experience for multi-step work. It can inspect notes, use tools, create Obsidi
> L64: The Copilot plugin is open source and works without a Copilot license when you use your own agent account, provider

## 星数曲线

```mermaid
xychart-beta
    title "logancyang/obsidian-copilot 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 8023 --> 8162
    line [8034, 8049, 8053, 8055, 8056, 8060, 8061, 8067, 8073, 8075, 8080, 8086, 8090, 8102, 8108, 8112, 8116, 8118, 8122, 8124, 8129, 8132, 8135, 8140, 8142, 8148, 8151]
```

2026-11-25 8,034 → 2026-12-24 8,151（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bcc0c871b34a` · [字段定义](../../DATASET.md)*
