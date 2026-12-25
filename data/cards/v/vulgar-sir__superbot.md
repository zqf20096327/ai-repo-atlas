# vulgar-sir/superbot

⭐ 3 · Go · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/vulgar-sir/superbot) · 个人维护 · 中文 README

**自托管多 Agent 协作平台：机器人共享房间、团队、工具与记忆**

以 Go 单二进制（serve/worker/migrate）+ Next.js 前端 + PostgreSQL 构成的自托管平台，可创建带人设、模型、工具策略、私有工作区与长期记忆的可配置机器人，放入房间协作：圆桌讨论、流水线、路由-工作者、无协调者的 @-mention 群聊等模式。机器人具备沙盒 Shell/Python、持久 Chromium 浏览器、XFCE 云电脑、MCP/Skills、连接器与 AES-256-GCM 加密保险库，部署栈内置自托管嵌入/STT/TTS 服务，提供 Docker Compose 部署与 Electron 桌面客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种多机器人房间模式：圆桌、流水线、路由-工作者、@-mention 群组
- 每机器人沙盒工作区、持久浏览器（noVNC 接管）与 XFCE 云电脑
- 相关性阈值召回、去重与每日整合的长期记忆机制
- 接入 OpenAI 兼容端点与 Anthropic Messages API，事件流可回放审计

## 适用场景

- 自建服务器上让多个机器人分工协作完成长任务
- 给机器人配浏览器/云电脑执行网页与桌面操作
- 通过 MCP、技能与连接器接入 GitHub/Slack/Notion 等工作流

## 场景标签

`多智能体` `聊天机器人` `Agent 记忆` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L12: **superbot** is a self-hosted, open-source multi-agent collaboration platform. Create configurable bots, put them i
> L60: - OpenAI-compatible providers (DeepSeek, Qwen, Moonshot, GLM, Volcengine Ark, Ollama, …) and the Anthropic Messages
> L144: 1. **Add a model provider** in **Settings → Providers** (DeepSeek, any OpenAI-compatible endpoint, Anthropic, or l

## 星数曲线

```mermaid
xychart-beta
    title "vulgar-sir/superbot 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 3, 3]
```

2026-12-10 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `57b27f595310` · [字段定义](../../DATASET.md)*
