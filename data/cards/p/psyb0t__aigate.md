# psyb0t/aigate

⭐ 19 · Shell · WTFPL · 推送 2026-12-19 · [GitHub](https://github.com/psyb0t/aigate) · [官网](https://ciprian.51k.eu/aigate-your-own-ai-infrastructure/) · 个人维护

**自托管 AI 网关：一个 OpenAI 兼容端点统一本地与云端模型**

以 Docker Compose 栈形式提供的自托管 AI 平台：经 nginx 路由到 LiteLLM，将云端 provider 与本地模型统一暴露在 http://localhost:4000/v1 的 OpenAI 兼容端点后，附带 LiteLLM 管理 UI。内置 Talkies（语音合成与转录）、Imagies（CPU 或 CUDA 图像生成与放大）、proxq 后台请求队列、PostgreSQL/Redis、对象存储、浏览器自动化、MCP 工具与 agent 代码执行。通过 .env 启用所需 provider 与工具，Redis 支撑的硬件锁协调本地模型使用。同时以 agent 技能形式集成到 Claude Code、Codex 与 OpenClaw。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | WTFPL |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Docker Compose 启动，统一 OpenAI 兼容端点（:4000/v1）
- LiteLLM 协调云端 provider 与本地模型，附管理 UI
- Imagies 图像生成支持 CPU 与 CUDA 两种模式
- agent 技能可装入 Claude Code / Codex / OpenClaw

## 适用场景

- 自托管统一网关接入多个云端与本地模型
- 给 agent 客户端挂载语音、图像、工具调用能力
- 用后台队列处理长耗时推理请求

## 场景标签

`模型网关` `浏览器自动化` `图像生成` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run local models, cloud providers, and MCP tools behind one self-hosted gateway. Aigate is a Docker Compose stack wi
> L34:             |-- /v1/ -> LiteLLM -> cloud providers and local models
> L38:             `-- service routes -> optional APIs and MCP tools

## 星数曲线

```mermaid
xychart-beta
    title "psyb0t/aigate 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-17", "2026-12-24"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-25 18 → 2026-12-24 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a3faf79cf34c` · [字段定义](../../DATASET.md)*
