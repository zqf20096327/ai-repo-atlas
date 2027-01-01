# aaronjmars/openroutercli

⭐ 18 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aaronjmars/openroutercli) · [官网](https://www.npmjs.com/package/@aaronjmars/openroutercli) · 个人维护

**面向人类与 LLM agent 的 OpenRouter 全端点命令行客户端**

非官方的 OpenRouter API CLI，基于 Node.js 22+，零 npm 依赖。覆盖 OpenAPI 规范中全部端点：聊天补全、嵌入、重排、语音、转录、视频、图像生成、批处理、模型发现、基准数据、账户与分析管理。浏览器 OAuth (PKCE) 登录，区分用户密钥与管理密钥并按命令自动路由；TTY 中流式输出，管道或 --json 时输出机器可读 JSON，含稳定退出码，面向脚本与 agent 集成设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 覆盖 OpenRouter 全部 API 端点，含 raw request 逃生口
- OAuth PKCE 浏览器登录，用户密钥/管理密钥双槽自动路由
- 每条命令支持 --json，稳定退出码，面向 agent 与脚本集成
- 提供 SKILL.md 供 Claude Code / Cursor 等 agent 使用

## 适用场景

- 在 shell 中直接发一次性提示词并解析 JSON 输出
- 为 agent/脚本接入 OpenRouter 推理与模型发现
- 对比不同模型并选择价格/吞吐最优的 provider 变体
- 监控余额与用量、为客户开卡管理密钥

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13:  Every OpenRouter endpoint, on the command line - for humans and LLM agents
> L20: - Streams chat completions in a TTY; emits clean JSON when piped or with `--json`. Built so an agent can `--json | 

## 星数曲线

```mermaid
xychart-beta
    title "aaronjmars/openroutercli 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-03 15 → 2027-01-01 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7aa234d5bd78` · [字段定义](../../DATASET.md)*
