# lbedner/aegis-stack

⭐ 154 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lbedner/aegis-stack) · [官网](https://aegis-stack.io) · 个人维护

**面向开发者的 FastAPI 全栈应用脚手架，含控制平面与 AI 组件**

基于 Copier 模板的 Python 全栈应用生成器：一条 uvx 命令生成带 API、worker、调度器、数据库、认证与 AI 服务的 FastAPI 应用，组件与服务可经合并式增删。内置控制平面 Twin/Overseer 展示运行状态，Illiana 依据系统图谱答疑并审查 PR，工具经 MCP 暴露给 agent。支持部署到自有 Hetzner/DigitalOcean 账户或任意 VPS，CLI 支持 9 种语言。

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

- uvx 一条命令生成可组合的 FastAPI 应用，组件/服务支持合并式增删
- 控制平面 Overseer 实时展示系统状态，工具经 MCP 暴露给 agent
- 推理组件支持 Ollama/llama.cpp/Splash 本地模型与语音 TTS/STT
- AI 服务基于 PydanticAI/LangChain 覆盖 7 家提供商

## 适用场景

- 生成带认证与支付的 SaaS MVP 起点
- 搭建接入本地 Ollama 模型的应用
- 为自建应用加一个可操作的系统控制台
- 让 coding agent 通过 MCP 调用应用自身工具

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L28: Aegis Stack gives you a complete FastAPI app, wired and running: API, workers, scheduler, database, auth and AI, wi
> L144: |**AI**|Conversational agents, RAG, model catalog, TTS and STT (PydanticAI / LangChain across 7 providers)|Optiona

## 星数曲线

```mermaid
xychart-beta
    title "lbedner/aegis-stack 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 149 --> 155
    line [150, 151, 152, 153, 154, 154]
```

2026-12-04 150 → 2027-01-02 154（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `a610f63dcf2d` · [字段定义](../../DATASET.md)*
