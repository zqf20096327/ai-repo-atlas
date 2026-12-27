# sesori-ai/sesori_apps_monorepo

⭐ 149 · Dart · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/sesori-ai/sesori_apps_monorepo) · [官网](https://sesori.com) · 组织维护

**让开发者在手机上监控与应答本地 AI 编码代理的移动应用**

Sesori 由手机应用（iOS/Android）、桌面端 Bridge CLI 与中继服务器组成：Bridge 在笔记本上与各 AI 编码代理并行运行，通过 WebSocket 连接中继，手机与电脑经 X25519 密钥交换后用 XChaCha20-Poly1305 端到端加密通信，中继只路由不透明的二进制帧。用户可在手机上浏览项目与会话、回答代理提问、批准步骤、停止或重启任务、接收实时通知，并支持语音或键盘输入。代码、提示与响应保留在本机。Bridge 采用 FSL-1.1-ALv2 源码可用许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 OpenCode、Codex CLI、Claude Code、Cursor、GitHub Copilot CLI 等 12 个编码代理的集成，多数经 ACP 协议
- X25519 密钥交换 + XChaCha20-Poly1305 端到端加密，中继只见密文帧
- 手机端可批准步骤、停止/重启任务并接收实时通知
- 本地优先：代码、提示与响应保留在用户机器上

## 适用场景

- 离开电脑后仍能在手机上应答编码代理的提问并批准其操作
- 长时间运行的代理任务完成时通过推送获知
- 在手机上查看和管理多个助手的项目会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Sesori is the mobile cockpit for your AI coding sessions — Claude Code, OpenAI Codex CLI, Cursor, GitHub Copilot CL
> L92: A lightweight Bridge runs on your laptop alongside your AI coding assistant. It connects to a relay server over Web
> L117: |Assistant|Integration|

## 星数曲线

```mermaid
xychart-beta
    title "sesori-ai/sesori_apps_monorepo 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-25", "2026-12-27"]
    y-axis "stars" 143 --> 150
    line [144, 145, 146, 147, 148, 149, 149]
```

2026-11-28 144 → 2026-12-27 149（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9afa7d22a3fb` · [字段定义](../../DATASET.md)*
