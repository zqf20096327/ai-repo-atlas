# harryzhz/dsh-external-agents

⭐ 3 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/harryzhz/dsh-external-agents) · 个人维护 · 中文 README

**在 DeepSeek Harness 中运行外部 Coding Agent CLI 的运行时插件**

为 DeepSeek Harness (DSH) Desktop 与 Web 提供可插拔的外部 CLI Agent 运行时插件，接入 Codex、Antigravity、Claude Code、TRAE CLI 及自定义 codex-app-server/ACP 协议 CLI。通过 ACP Stdio 与 codex app-server 两条通道注册运行时，适配事件、工具调用与审批流程，支持流式输出、会话断线续接与跨重启恢复。安装不修改 DSH 原生配置，需 Node.js ≥ 22 与本机已登录的外部 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 codex app-server 与 ACP Stdio 两条通道接入四类外部 CLI
- 支持流式推理、工具调用卡片、审批提问与会话续接
- 零侵入：不改动 DSH 原生配置与预设，仅扩展外部 Agent 预设
- 零运行期外部依赖，与 dsh-lark-bridge 同装后自动发现

## 适用场景

- 在 DeepSeek Harness 桌面端或 Web 端使用已安装的 Claude Code/Codex CLI
- 把本地 Coding Agent 接入飞书群作为在线研发助手
- 为自定义 ACP/codex-app-server CLI 配置接入通道

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: 为 DeepSeek Harness (DSH) Desktop 与 Web 提供可插拔的外部 CLI Agent 运行时：**Codex**、**Antigravity**、**Claude Code**、**TRAE CLI 
> L27:   DSH["DeepSeek Harness<br/>Desktop / Web"] --> Plugin["dsh-external-agents 插件<br/>运行时注册 · 事件/工具/审批适配 · 会话续接"]

## 星数曲线

```mermaid
xychart-beta
    title "harryzhz/dsh-external-agents 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b39c14013156` · [字段定义](../../DATASET.md)*
