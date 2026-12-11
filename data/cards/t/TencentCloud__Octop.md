# TencentCloud/Octop

⭐ 13,215 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/TencentCloud/Octop) · [官网](https://octop.cloud) · 组织维护 · 中文 README

**自托管多用户多 agent AI 助手平台**

Octop 是一个开源自托管 AI 助手平台，面向家庭和小团队。单进程运行提供 Web 控制台、CLI、多平台 IM 通道（飞书、钉钉、QQ、微信、Telegram、Discord 等）与 cron 自动化，数据默认存于 ~/.octop/（SQLite，可选 PostgreSQL）。核心机制包括多专家/多 agent 架构与 AgentTeams 调度、可迁移的 Octop Memory 记忆、基于 RAG 的知识库、OAuth+MCP Connectors、ACP 双向集成（可委托给 OpenCode/Claude Code 等编码 agent）、浏览器自动化与远程桌面。提供 macOS/Linux/Windows 一行安装脚本与桌面客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多用户多专家架构，单进程提供 Web/CLI/IM/cron 多入口
- Octop Memory 层级记忆随工作区迁移
- 知识库 RAG 与 Connectors（OAuth+MCP）扩展
- ACP 双向集成，可委托 OpenCode/Claude Code/Codex 等

## 适用场景

- 家庭共享一个自托管助手，按成员分配不同 agent
- 通过飞书/钉钉/微信等 IM 与个人助理对话并执行定时任务
- 把编码任务委托给 OpenCode/Claude Code 等外部 agent
- 用浏览器自动化和远程桌面处理表单与 GUI 操作

## 场景标签

`AI 助手` `多智能体` `Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L28: **Octop** is an open-source, self-hosted AI assistant. It's not just a tool — it's a digital life form that can ope
> L55: Octop is a self-hosted AI assistant platform for households and small teams. It runs a single process that serves a
> L44: |📚|**Knowledge base**|RAG over your documents; share corpora within a deployment and ground answers in your private

## 星数曲线

```mermaid
xychart-beta
    title "TencentCloud/Octop 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 11866 --> 13337
    line [11988, 12028, 12043, 12057, 12118, 12166, 12214, 12265, 12308, 12321, 12337, 12422, 12491, 12525, 12592, 12622, 12640, 12686, 12743, 12752, 12799, 12952, 12984, 13058, 13215, 13215]
```

2026-11-12 11,988 → 2026-12-11 13,215（+1,227）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `3f64be32df0d` · [字段定义](../../DATASET.md)*
