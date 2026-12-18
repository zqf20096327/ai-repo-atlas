# fajarhide/contexere

⭐ 383 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/fajarhide/contexere) · [官网](https://omni.weekndlabs.com/docs) · 个人维护 · 中文 README

**为 AI 编程代理压缩上下文并脱敏密钥的 CLI 层**

Contexere（前身为 OMNI）以钩子/MCP 形式嵌入 Claude Code、Codex CLI、Cursor 等编程代理环境：在工具输出送达模型前剔除进度噪声、以句柄替代已读文件、将输出中的密钥替换为 [REDACTED]，并提供 doctor 自检、stats 节省统计与 scan 密钥指纹扫描。按支持程度分 Full/Handoff-first/MCP-only 三档接入不同代理。经 brew 或安装脚本分发，Apache 2.0 许可。技能、密钥代理与跨机记忆等功能标注为规划中，尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型读取前改写工具输出：去噪声、折叠已读文件、脱敏密钥
- doctor 检查各代理钩子与 MCP 服务器连通性，scan 按指纹列出已泄露密钥
- 按三档接入 17 个代理（Full/Hook/MCP-only）
- 自称单命令约 21 ms 开销，本地留存被移除内容可一键找回

## 适用场景

- 让 Claude Code/Codex 等代理在多台机器间保持一致的工作流与配置
- 防止 API 密钥出现在送达模型的工具输出中
- 降低长会话中重复文件与构建日志消耗的 token

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Your AI agent, the same in every environment: its workflow, tools and access come with it, and its keys never reach
> L17:  Contexere as one layer woven between Claude Code, Codex, Cursor, Gemini CLI, OpenClaw, Hermes, Pi and VS Code. Red
> L23: The goal: take Contexere to a new VPS or laptop, and your agent arrives knowing its workflow, with its access to MC

## 星数曲线

```mermaid
xychart-beta
    title "fajarhide/contexere 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-18"]
    y-axis "stars" 378 --> 384
    line [379, 380, 381, 380, 381, 382, 383, 383]
```

2026-11-19 379 → 2026-12-18 383（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dc5d4796325d` · [字段定义](../../DATASET.md)*
