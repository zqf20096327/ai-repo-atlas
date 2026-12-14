# nikzlabs/shipit

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/nikzlabs/shipit) · [官网](https://ship-it.ai/) · 组织维护

**自托管聊天式 IDE：在沙箱容器中运行编码 agent**

浏览器访问的聊天驱动 IDE，用于在自己的工程流程中运行编码 agent。每个会话在隔离容器中运行并对应独立分支与工作区，可并行多个会话；每会话运行完整应用栈供 Web/Android 预览。支持多种 agent harness（Claude Code、Codex、OpenCode 等），可接入用户已有的 Anthropic/OpenAI/DeepSeek/OpenRouter 订阅或 API key，并内置 PR、CI、review 等 GitHub 工作流。通过 Docker 部署于本地或 Ubuntu VPS，无内置认证，需经 Tailscale/Cloudflare 隧道访问；安全机制包括容器隔离、默认拒绝出站防火墙与代理凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 并行隔离容器会话，每会话独立分支与工作区
- 每会话运行完整应用栈，支持 Web/Android 实时预览
- 内置出站默认拒绝的 per-agent 防火墙与提交时密钥扫描
- 移动端优先访问，支持语音

## 适用场景

- 让编码 agent 在真实分支和完整应用栈上并行开发多个任务
- 在 IDE 内完成 PR、CI、review 的 GitHub 流程
- 通过手机远程查看和推进 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: ShipIt is a browser-based, chat-driven IDE for running coding agents through your
> L14: - **Parallel sessions in isolated containers** — run many agents at once, each with its own branch
> L20:  - Supported harnesses: Claude Code, Codex, OpenCode, OpenCode 2, Grok Build, and Antigravity.

## 星数曲线

```mermaid
xychart-beta
    title "nikzlabs/shipit 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-13 10 → 2026-12-14 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `997f89a46f59` · [字段定义](../../DATASET.md)*
