# Dodaios/Dodaios

⭐ 529 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Dodaios/Dodaios) · [官网](https://dodaios.ai) · 组织维护

**为多编码 agent 提供统一桌面助手与并行调度的开源 IDE**

开源桌面应用（Windows/macOS/Linux），在编码 CLI 之上提供一层个人助手：以文本或语音描述任务，助手从会话记录回溯既往决策、生成基于仓库的 brief，派发给 Claude Code、Codex、Cursor CLI 等编码工具并行执行，并将结果汇总回同一聊天。支持 2-8 个 agent 的多模型 Team Thread、Git worktree 隔离、diff 验证、离线语音识别与手机远程审批。使用用户自有的订阅、API key 或本地模型，默认进入审批模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个助手生成 repo-grounded brief 并并行派发给多个编码 CLI
- 多模型 Team Thread：2-8 个 agent 运行独立计划、互评与跨模型审查
- 通过各 CLI 官方二进制驱动，保留原生工具、MCP 与登录态
- 可选离线语音识别（NVIDIA Parakeet）与 QR 码手机配对审批

## 适用场景

- 同时管理多个编码 agent 而不手动切换窗口和重复提示词
- 让不同模型家族的 agent 互相评审直至一致通过
- 合并前检查委托运行的 diff 是否削弱或删除了测试

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11:  Dodaios is an open-source desktop app (Windows, macOS, Linux) with one personal assistant above your coding agents
> L64: - **Your subscriptions, API keys, or local models.** Dodaios drives each coding CLI through its own official binary
> L72: |**Coding CLIs (10)**|Claude Code, OpenAI Codex, Cursor CLI, OpenCode, Kimi Code, GLM Coding Plan *(runs Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "Dodaios/Dodaios 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 456 --> 535
    line [462, 465, 469, 473, 475, 477, 480, 482, 483, 485, 488, 489, 491, 493, 495, 497, 498, 500, 501, 500, 503, 505, 509, 529]
```

2026-11-28 462 → 2026-12-31 529（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7b6e98bdb3da` · [字段定义](../../DATASET.md)*
