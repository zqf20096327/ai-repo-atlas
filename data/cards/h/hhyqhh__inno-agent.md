# hhyqhh/inno-agent

⭐ 1,814 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/hhyqhh/inno-agent) · [官网](https://hhyqhh.github.io/inno-agent-website) · 个人维护 · 中文 README

**面向个人学习者的 AI 学习代理：分层记忆+主动调度**

基于 Pi coding-agent SDK 构建的单用户学习代理，未修改 SDK 内核，学习行为通过注册工具与扩展钩子实现。核心机制为三层记忆：L1 学习者画像（可检视、可编辑）、L2 wiki 知识库（BM25+知识图混合检索、PDF/Office 摄取）、L3 会话记录（SQLite FTS5 跨对话检索）；外层包裹 cron 调度器、飞书/微信 IM 通道与 Practice Lab 网页终端。架构上明确单进程单会话、无多用户并发与横向扩展，提供桌面端（Electron）、Web UI 与终端 CLI 三种形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层记忆：学习者画像 / wiki 知识库 / 跨对话召回
- 自然语言创建 cron 任务的主动调度器
- 飞书（原生）与微信 iLink 登录的个人 IM 通道
- 可插拔 provider：任意 openai-completions 或 anthropic-messages 端点

## 适用场景

- 作为长期学习伴侣记录学习目标、误区与偏好
- 通过微信/飞书接收主动复习提醒
- 在 Practice Lab 终端里做练习并获得可追溯的个性化讲解

## 场景标签

`Agent 记忆` `知识库管理` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: > An open-source **personal learning agent** with layered memory, a proactive scheduler, multi-channel messaging, an
> L18: Inno Agent is a single-learner companion that organizes long-term learning support into three explicit memory layer
> L57: - 🔌 **Pluggable providers** — any `openai-completions` or `anthropic-messages` endpoint (Anthropic, OpenAI, DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "hhyqhh/inno-agent 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1568 --> 1836
    line [1590, 1602, 1613, 1624, 1639, 1652, 1663, 1675, 1684, 1693, 1708, 1729, 1734, 1737, 1744, 1722, 1736, 1747, 1761, 1748, 1758, 1772, 1781, 1798, 1807, 1814]
```

2026-11-27 1,590 → 2026-12-26 1,814（+224）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `224a214976a0` · [字段定义](../../DATASET.md)*
