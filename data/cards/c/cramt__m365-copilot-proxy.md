# cramt/m365-copilot-proxy

⭐ 200 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/cramt/m365-copilot-proxy) · 个人维护

**把已有 M365 Copilot 许可封装为 OpenAI 兼容后端，供编程 agent 使用**

将 Microsoft 365 Copilot 的 SignalR WebSocket 私有协议翻译为 OpenAI 兼容的 /v1/chat/completions 接口，使已有企业 Copilot 许可的工作/学校账号可作为 pi、OpenClaw 等编程 agent 的模型后端。工具调用通过 Markdown 围栏格式模拟，并借助 Copilot Studio agent 与 shell 路由机制使多轮 agentic 循环可行；支持会话复用节省配额、reasoning_content 透传。限制：仅支持 Entra ID 工作账号，登录需 TOTP 种子或交互式审批。以 TypeScript/pnpm 从源码构建。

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

- 将 M365 Copilot WebSocket/SignalR 协议封装为 OpenAI 兼容 HTTP 接口
- Markdown 围栏模拟工具调用，shell 路由实现多轮 agentic 任务
- 首次使用自动经 PowerPlatform API 创建 Copilot Studio agent 注入系统提示
- 会话复用节省每会话 600 条消息配额，reasoning_content 流式透传

## 适用场景

- 用公司已有的 M365 Copilot 许可给编程 agent 做模型后端
- 让 pi / OpenClaw 等 OpenAI 兼容客户端接入企业 Copilot
- 无额外 API 预算时运行 agentic 编码任务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use Microsoft 365 Copilot as an LLM backend for OpenAI-compatible coding agents like pi and OpenClaw. Wraps M365 Cop
> L11: 1. **Standalone proxy** — HTTP server with `/v1/chat/completions` and `/v1/models` endpoints. Works with any OpenAI
> L12: 2. **OpenClaw plugin** — Config generator + setup CLI for OpenClaw's provider system.

## 星数曲线

```mermaid
xychart-beta
    title "cramt/m365-copilot-proxy 星数(近 21 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28"]
    y-axis "stars" 150 --> 204
    line [156, 159, 162, 164, 165, 154, 168, 170, 173, 174, 175, 176, 180, 181, 183, 184, 185, 187, 191, 195, 200]
```

2026-10-26 156 → 2026-11-28 200（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `54b0d93e36d5` · [字段定义](../../DATASET.md)*
