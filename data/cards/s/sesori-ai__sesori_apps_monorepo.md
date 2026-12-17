# sesori-ai/sesori_apps_monorepo

⭐ 147 · Dart · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/sesori-ai/sesori_apps_monorepo) · [官网](https://sesori.com) · 组织维护

**在手机上远程监控并操控本机 AI 编码 agent 的应用**

Sesori 由手机端 App（iOS/Android）、桌面端 Bridge CLI 与中继服务器组成：Bridge 与本机运行的 AI 编码助手（Claude Code、Codex CLI、Copilot CLI、Cursor、OpenCode 等 12 种）建立本地连接，经 WebSocket 中继与手机配对；用户可在手机上浏览项目与会话、回答提问、批准步骤、启停任务并接收实时通知。流量经 X25519 密钥交换与 XChaCha20-Poly1305 端到端加密，中继只转发不透明的加密帧。许可为 FSL-1.1-ALv2（source-available）。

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

- 支持 12 种 AI 编码助手的接入（原生协议与 ACP 两种集成方式），可在同一 Bridge 上并行运行
- 手机端浏览会话、回答提问、批准步骤、启停任务，并推送实时通知
- 端到端加密：X25519 临时密钥交换 + XChaCha20-Poly1305，中继不见明文数据
- 提供 App Store / Google Play 安装包与 Bridge CLI 安装脚本

## 适用场景

- 离开电脑后继续在手机上推进 AI 编码任务
- 长时间运行的编码任务完成或需要批准时即时收到通知
- 多人/多设备场景下以端到端加密方式远程访问本机 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Sesori is the mobile cockpit for your AI coding sessions — OpenCode, OpenAI Codex CLI, GitHub Copilot CLI, Google A
> L92: A lightweight Bridge runs on your laptop alongside your AI coding assistant. It connects to a relay server over Web
> L119: |OpenCode|Deep native integration with a bridge-managed runtime.|

## 星数曲线

```mermaid
xychart-beta
    title "sesori-ai/sesori_apps_monorepo 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-17"]
    y-axis "stars" 142 --> 148
    line [143, 144, 145, 146, 147, 147]
```

2026-11-18 143 → 2026-12-17 147（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8b216c4edc0d` · [字段定义](../../DATASET.md)*
