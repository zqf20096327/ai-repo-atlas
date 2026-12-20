# sesori-ai/sesori_apps_monorepo

⭐ 148 · Dart · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/sesori-ai/sesori_apps_monorepo) · [官网](https://sesori.com) · 组织维护

**从手机远程监控与操控本机 AI 编码 Agent 的配套应用**

Sesori 由手机端应用（iOS/Android）、桌面端（macOS/Linux）与 Bridge CLI 组成：Bridge 在本机与各编码助手对接，经 WebSocket 连接中继服务器，手机接入同一中继查看项目、会话与通知，并可在手机上回答问题、批准步骤、停止或重启任务。传输采用 X25519 密钥交换与 XChaCha20-Poly1305 端到端加密，中继只路由加密帧。Bridge 以 Functional Source License（FSL-1.1-ALv2）发布，凭据仅保存在本机。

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

- 支持 12 种编码助手的接入（OpenCode、Codex CLI、Copilot CLI、Claude Code、Cursor、Grok Build 等），多种基于 ACP 协议
- 手机端远程批准、答复与停止/重启任务，含语音输入
- X25519 + XChaCha20-Poly1305 端到端加密，中继不接触应用数据
- Bridge 为 source-available（FSL-1.1-ALv2），可审计本机运行代码

## 适用场景

- 离开电脑后继续监控和推进 AI 编码会话
- 长时间运行的任务完成或需要批准时在手机上收到通知并响应
- 在同一台机器上并行管理多个编码助手的会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Sesori is the mobile cockpit for your AI coding sessions — OpenCode, OpenAI Codex CLI, GitHub Copilot CLI, Google A
> L92: A lightweight Bridge runs on your laptop alongside your AI coding assistant. It connects to a relay server over Web
> L111: - **Source-available license.** Released under the Functional Source License, Version 1.1, Apache 2.0 Future Licen

## 星数曲线

```mermaid
xychart-beta
    title "sesori-ai/sesori_apps_monorepo 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-20"]
    y-axis "stars" 142 --> 149
    line [143, 144, 145, 146, 147, 148, 148]
```

2026-11-21 143 → 2026-12-20 148（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b0c6a816bc80` · [字段定义](../../DATASET.md)*
