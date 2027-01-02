# Seddik-Turki/minions

⭐ 11 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Seddik-Turki/minions) · [官网](https://github.com/Seddik-Turki/minions/releases/tag/ci-starter-2026-12-10) · 个人维护

**让 Claude Code/Codex 将任务委派给免费托管或本地模型并追踪 token 用量**

作为 Claude Code 与 Codex 的配套工具，通过 MCP 将独立子任务委派给免费托管端点或本地运行时上的 worker，主 agent 继续工作并收集带证据的简短回答。提供 connect/session-check/host-status 等 CLI 命令做连接验证与委派凭据核验，支持后台并行 worker（每服务器 8 个），README 给出 host token 用量的对比测量数据，并注明与父级直接读文件相比节省可能更小或不存在。需要 Node.js 22+ 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 向 Claude Code/Codex 注册委派工具并核验会话凭据
- 支持 OpenRouter、Groq、Google AI Studio、Cloudflare 等免费托管路由与 OpenCode 免 key 路径
- 检测 Ollama、LM Studio、llama.cpp、Docker Model Runner 本地 worker
- 后台并行 worker（每服务器 8 个）与 host token 用量追踪

## 适用场景

- 让主编码 agent 委派日志排查、跨文件追踪等子任务以减少 host token 消耗
- 在本地运行时上配置免费 worker 进行任务委派
- 核验委派会话确实由所声称的 provider 与模型完成

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give your coding agent a crew.** Claude Code or Codex assigns independent missions to free workers, keeps working,
> L27: 2. From the checkout, run `node bin/free-sidekick.mjs connect --workspace "<project>" --host codex --fallback FreeO
> L66: - On a fresh profile, plain `connect` checks Ollama, LM Studio, llama.cpp and Docker Model Runner for a running loc

## 星数曲线

```mermaid
xychart-beta
    title "Seddik-Turki/minions 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 12
    line [5, 7, 8, 9, 10, 11, 11]
```

2026-12-12 5 → 2027-01-02 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `e3a9496b6481` · [字段定义](../../DATASET.md)*
