# sibillo-ai/sibillo

⭐ 12 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/sibillo-ai/sibillo) · [官网](https://sibillo.org/) · 组织维护

**自托管家庭私有 AI 助手：搜索、文档、代码沙盒与定时任务**

部署在自有 Linux 服务器上的家庭 AI 助手，以 Docker Compose 方式运行。每位家庭成员拥有独立的对话、记忆、文件与预算，数据由 Postgres 行级安全隔离。每段对话在 gVisor 沙盒中运行代码，含网络守卫限制出站访问；支持网页搜索（自建 SearXNG）、生成文档/PDF/图表、定时与事件任务、语音输入输出，并可接入 Home Assistant、GitHub 与任意 MCP 服务。无遥测、无更新检查，每晚自动加密备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每对话独立 gVisor 沙盒，网络出站由用户控制
- 多成员账户隔离：独立对话、记忆、文件与预算
- 定时/webhook/事件驱动的后台任务
- 接入 Home Assistant、GitHub 与任意 MCP 服务

## 适用场景

- 在自己服务器上为全家搭建私有 AI 助手
- 让助手定时执行每日新闻简报等后台任务
- 连接智能家居与 GitHub 等服务并控制授权

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A private AI assistant for your whole household, on your own server.**
> L31: - 🧠 **Your models.** Ollama, llama.cpp, vLLM, LM Studio or OpenRouter, local
> L143:  Every member of the household reaches Sibillo on your server over HTTPS. Sibillo talks to the models you choose a

## 星数曲线

```mermaid
xychart-beta
    title "sibillo-ai/sibillo 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 3 --> 13
    line [4, 10, 12, 12]
```

2026-12-04 4 → 2026-12-28 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `84d1204886df` · [字段定义](../../DATASET.md)*
