# Clixad/cli

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Clixad/cli) · [官网](https://clixad.io) · 组织维护

**终端里的免费编码 agent：经 Clixad 计费网关调用模型**

运行在终端的编码 agent CLI，将模型调用经 Clixad 计量网关路由，按免费额度+积分计费，免费额度每日 UTC 0 点重置，签到与调查可提升当日上限。可读写文件、执行 shell、搜索网页、读图、后台任务、子 agent 委托与 MCP 服务器接入，改动前默认请求许可。额度耗尽时可切换 OpenRouter key 或本地模型（Ollama/LM Studio/OpenAI 兼容服务）继续。需 Node.js ≥20；网关为外部服务，不接受 PR，处于 beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型调用经 Clixad 计量网关，免费额度每日重置并可签到提升
- 支持权限模式切换、破坏性命令黑名单与改动前确认
- 额度耗尽时可切 OpenRouter key 或本地 Ollama/LM Studio 继续运行
- 支持 .mcp.json 配置 MCP 服务器及子 agent 委托搜索

## 适用场景

- 在终端用自然语言完成编码任务并控制成本
- 免费额度内日常使用编码 agent
- 用自己的 OpenRouter key 或本地模型驱动 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A terminal coding agent that routes model calls through the Clixad metering gateway. No
> L51: It reads, searches and edits files and runs shell commands in the directory you start it in, asking
> L93: The source is at <https://github.com/clixad/cli>. It is the CLI only: the gateway it talks to,

## 星数曲线

```mermaid
xychart-beta
    title "Clixad/cli 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-06", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6 --> 15
    line [7, 8, 12, 14, 14]
```

2026-11-29 7 → 2026-12-31 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `250c8532592a` · [字段定义](../../DATASET.md)*
