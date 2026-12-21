# l33tdawg/sage

⭐ 271 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/l33tdawg/sage) · [官网](https://orcid.org/0009-0001-7248-2411) · 个人维护

**为 AI agent 提供可审计治理记忆与消息层**

SAGE 是面向 AI agent 的治理化记忆与消息层：每条记忆由 agent 签名写入，经可审查的准入流程提交，按权限与分类控制可读范围，并保留审计历史。个人安装运行单个 CometBFT 验证者，多验证者网络需 BFT 法定人数。本地默认存储，可选联邦、连接器与远程模型提供方；支持 vault 静态加密。通过 MCP、Python SDK 或签名 REST API 接入 Claude Code、Codex、Cursor 等 MCP 客户端，附带 CEREBRUM 本地仪表盘管理准入、权限与召回调优。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 签名记忆 + 准入生命周期 + 审计追溯
- 基于 CometBFT 的 BFT 共识提交（多验证者需法定人数）
- MCP / Python SDK / 签名 REST API 三种接入方式
- CEREBRUM 本地仪表盘：3D 记忆脑图、链健康、权限与召回调优

## 适用场景

- 让 agent 跨会话保留并复用设计决策与经验教训
- 对 agent 写入的记忆做审查准入与权限管控
- 多 agent 间的任务分配、认领与运行时交接

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAGE is a governed memory and messaging layer for AI agents. Every memory is
> L15: Works with Claude Code, Codex, Cursor and other MCP-capable clients. Developers
> L161: |MCP|Giving an existing AI client memory and coordination tools|Connection guide · MCP reference|

## 星数曲线

```mermaid
xychart-beta
    title "l33tdawg/sage 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 264 --> 272
    line [265, 266, 267, 268, 269, 270, 271, 271]
```

2026-11-22 265 → 2026-12-21 271（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b35928f4bdcf` · [字段定义](../../DATASET.md)*
