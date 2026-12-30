# Keksuccino/Claude-Prompt-Tweaker

⭐ 4 · TypeScript · Unlicense · 推送 2026-12-06 · [GitHub](https://github.com/Keksuccino/Claude-Prompt-Tweaker) · 个人维护

**查看并编辑 Claude Code 注入的系统指令与上下文的 mod**

面向 Claude Code 终端版及桌面 App Code 标签页的 mod：展示除用户消息外发送给模型的全部内容，包括系统提示词各分节、对话开头注入的上下文（如 CLAUDE.md 与日期）、运行中自动注入的消息、工具描述与会话历史，允许逐项替换、查找替换或移除。通过 /tweaker 命令打开，支持一键还原原始文本与暂停全部编辑；编辑的生效范围因对象类型而异（当前消息或新会话）。桌面 App 注入的指令仅可读取不可修改。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取/重写/删除 Claude Code 系统提示词的每个分节，可选完整或精简版本
- 修改对话开头注入的上下文（CLAUDE.md、日期等）而无需改动文件本身
- 逐条保留、重写或移除自动注入的消息，以及重写或移除工具描述
- 按会话查看历史发送内容并从中编辑

## 适用场景

- 查看 Claude Code 实际发送给模型的指令内容
- 按需删减或改写系统提示词分节与注入消息
- 移除或改写工具描述以调整模型可用工具

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A mod for Claude Code, in the terminal and in the Code tab of the Claude desktop app. It shows you everything Claude
> L7: - **System Prompt:** read every section of Claude Code's system prompt, rewrite or drop any of them, add your own, a
> L20: Type `/tweaker` to open it. Open any item to replace its text, find and replace parts of it, or drop it. **Reset to

## 星数曲线

```mermaid
xychart-beta
    title "Keksuccino/Claude-Prompt-Tweaker 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-26", "2026-12-30"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-30 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ffefce0feb90` · [字段定义](../../DATASET.md)*
