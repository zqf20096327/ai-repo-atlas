# sesori-ai/sesori_apps_monorepo

⭐ 148 · Dart · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/sesori-ai/sesori_apps_monorepo) · [官网](https://sesori.com) · 组织维护

**在手机上远程查看与控制本地 AI 编码代理的工具**

Sesori 由手机应用（iOS/Android）与桌面端 Bridge CLI 组成：Bridge 与本机上的 AI 编码助手连接，经 WebSocket 中继服务器在手机与电脑之间转发端到端加密消息（X25519 密钥交换 + XChaCha20-Poly1305）。用户可在手机上浏览项目与会话、回答代理提问、批准或停止任务、接收完成通知，支持语音或键盘输入。Bridge 采用 Functional Source License 1.1 许可，中继不存储应用数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenCode、Codex CLI、Copilot CLI、Claude Code、Cursor 等 12 种编码助手集成
- 端到端加密：X25519 密钥交换与 XChaCha20-Poly1305 加密，中继仅路由不透明帧
- 手机端实时通知、任务批准/停止/重启与语音输入
- macOS/Linux 脚本安装，Windows PowerShell 脚本，亦支持 npx/bunx 启动

## 适用场景

- 离开电脑时用手机继续响应编码代理的提问与审批
- 长时间运行任务完成时接收推送通知
- 在多台助手会话之间切换并并行管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Sesori is the mobile cockpit for your AI coding sessions — OpenCode, OpenAI Codex CLI, GitHub Copilot CLI, Google A
> L92: A lightweight Bridge runs on your laptop alongside your AI coding assistant. It connects to a relay server over Web
> L92: A lightweight Bridge runs on your laptop alongside your AI coding assistant. It connects to a relay server over Web

## 星数曲线

```mermaid
xychart-beta
    title "sesori-ai/sesori_apps_monorepo 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-22"]
    y-axis "stars" 142 --> 149
    line [143, 144, 145, 146, 147, 148, 148]
```

2026-11-23 143 → 2026-12-22 148（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0f269ff25d0a` · [字段定义](../../DATASET.md)*
