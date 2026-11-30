# Juwan-Hwang/omni2api

⭐ 57 · Rust · MIT · 推送 2026-11-03 · [GitHub](https://github.com/Juwan-Hwang/omni2api) · [官网](juwanh.com/lab/omni2api) · 个人维护

**把任意终端里的 agent 或人变成 OpenAI 兼容 API**

一个 Rust 编写的自托管代理服务器：在服务器中留出一个「座位」，由能在终端工作的 AI agent（或通过 OpenHuman 由人）占据并响应请求。对外提供 OpenAI Chat Completions/Responses 与 Anthropic Messages 兼容端点，覆盖 images、audio、video、embeddings、batches、realtime、Assistants、Agents API 等接口；剥离调用方 system prompt 与工具 schema，将 tool_calls 路由回座位 agent 的沙箱执行。安装用一行脚本，需座位 agent 持续在线逐轮回答，响应速度取决于该 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将任意可操作终端的 agent 或人转换为 OpenAI/Anthropic 兼容 API 端点
- 真实的 tool_calls 路由：座位 agent 的命令成为调用方沙箱中执行的工具调用
- 覆盖 images/audio/video/embeddings/batches/realtime/Assistants/Agents 等多组 API 端点
- 支持本地非云端 agent 作为座位，免费快速隧道开箱即得公网地址

## 适用场景

- 让没有 API 的本地 agent 可被任何 OpenAI 兼容工具调用
- 在 IDE/CLI 编码助手中以自己的 agent 作为模型后端
- 临时把一个人类专家接入自动化工具链（OpenHuman）

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Turn anything that can sit at a terminal into an OpenAI-compatible API
> L17: Start the server and it holds a **seat** where a model would normally be.
> L159: Anthropic Messages. Tested end to end with Claude Code, Codex, OpenCode,

## 星数曲线

```mermaid
xychart-beta
    title "Juwan-Hwang/omni2api 星数(近 14 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-28", "2026-11-30"]
    y-axis "stars" 35 --> 59
    line [41, 43, 44, 45, 46, 48, 37, 52, 53, 54, 55, 56, 57, 57]
```

2026-10-28 41 → 2026-11-30 57（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `98bd47b85b60` · [字段定义](../../DATASET.md)*
