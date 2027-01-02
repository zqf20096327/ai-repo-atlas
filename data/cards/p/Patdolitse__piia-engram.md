# Patdolitse/piia-engram

⭐ 161 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Patdolitse/piia-engram) · [官网](https://pypi.org/project/piia-engram/) · 个人维护 · 中文 README

**本地优先的个人 AI 工作身份层，跨 MCP 编码工具携带记忆**

面向使用多个 AI 编码工具的开发者：以本地 JSON/Markdown 文件存储用户身份、偏好、质量标准、经验教训与关键决策，通过 MCP server 供 Claude Code、Codex、Cursor 等客户端读取同一份知识。关键机制包括分级审批写入（高风险项需用户确认）、Memory Lens 只读预览、会话洞见提取、playbook 自动草拟与本地工具注册表；数据默认明文本地存储，可选字段级 AES-256-GCM 加密，AGPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 身份与知识存于 ~/.engram/ 本地 JSON/Markdown，可查看编辑迁移
- 19 个核心 MCP 工具 + 40 个高级工具（ENGRAM_TOOLS=all 开启）
- 分级审批治理：高风险写入待审，Memory Lens 预览 AI 实际收到的内容
- 会话洞见提取与 playbook 自动草拟、跨项目知识继承

## 适用场景

- 在 Claude Code、Codex、Cursor 之间切换时携带同一份工作偏好与经验教训
- 让 AI 记住我的代码标准和质量底线，新会话不必重复说明
- 非 MCP 工具（ChatGPT/Gemini/Kimi）用导出的 Markdown 身份卡延续上下文

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: Claude Code, Codex, Cursor, Windsurf, and other MCP-compatible tools can start from the same AI work identity layer 
> L29: > **TL;DR:** piia-engram is a local-first personal AI identity layer. It helps multiple coding agents start from th
> L64: The wizard auto-detects your AI tools — Claude Code, Cursor, Codex, Claude Desktop — lists the exact config files i

## 星数曲线

```mermaid
xychart-beta
    title "Patdolitse/piia-engram 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-31", "2027-01-02"]
    y-axis "stars" 159 --> 167
    line [166, 160, 161, 161]
```

2026-12-03 166 → 2027-01-02 161（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e0d8a58e197c` · [字段定义](../../DATASET.md)*
