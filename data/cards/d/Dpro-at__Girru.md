# Dpro-at/Girru

⭐ 2,379 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Dpro-at/Girru) · [官网](https://girru.dev) · 组织维护

**面向个人与团队的多 Agent 桌面工作区，统一接入云端与本地模型**

开源桌面应用（macOS/Windows/Linux），将多个 AI agent、项目、工具与联网计算机组织进一个工作区。每个 agent 有独立角色、性格、工具与记忆，可按部门分工协作；共享项目记忆跨会话保留上下文，本地用 qwen3-embedding:0.6b 做记忆检索。通过已有订阅账号接入 Claude/ChatGPT/Grok/Gemini 或本地模型，另提供 Girru Store 扩展生态与带后量子加密的 Vault 密钥管理。Android/iPhone 版尚未发布，部分功能标注随下次发布提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 团队协作：角色、部门、权限与共享对话
- 本地记忆检索：qwen3-embedding:0.6b，README 称 100 万条记忆 36ms 检索
- 支持通过已有订阅接入 Claude Code、Codex、Google Antigravity
- Girru Vault：AES-256-GCM 加密与 ML-KEM-768 后量子共享

## 适用场景

- 把多个云端订阅账号和本地模型统一到一个桌面工作区管理
- 让不同专长的 agent 按部门分工完成同一项目的任务
- 为团队构建共享项目记忆，减少重复交代上下文
- 集中加密管理密码、AI key 与 SSH key 并让 agent 受控调用

## 场景标签

`多智能体` `AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: Girru is an open-source workspace that brings your AI agents, projects, tools, and connected computers into one pla
> L23: - **Not one assistant — a team.** Each agent has its own role, personality, voice and memory, like employees in a c
> L182: Girru brings conversations, knowledge, tasks, tools, and agent roles into a connected workspace. Organise agents i

## 星数曲线

```mermaid
xychart-beta
    title "Dpro-at/Girru 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 2606
    line [107, 108, 110, 112, 113, 114, 115, 119, 120, 122, 124, 943, 1491, 1492, 1481, 1918, 2017, 2022, 2125, 2128, 2132, 2379]
```

2026-11-17 107 → 2026-12-16 2,379（+2,272）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `18b103ce2765` · [字段定义](../../DATASET.md)*
