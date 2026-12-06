# modfin/bellman

⭐ 71 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/modfin/bellman) · 组织维护

**统一接口调用多家 LLM 的 Go 库与代理服务**

Bellman 由两部分组成：Go 库直接对接多家 LLM 厂商，bellmand 服务以 HTTP API 形式提供代理，用一个 API key 接入所有厂商，便于在模型与厂商之间切换。接口覆盖聊天、结构化输出、工具调用、二进制输入（图片/PDF）、嵌入、决策模型及推理级别控制，支持 Go struct 注解生成 JSON schema，并提供简单 agent 辅助库。需准备各厂商 API key，本地模型需安装 Ollama。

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

- Go 库与 bellmand 代理服务双形态，单一 API key 接入所有厂商
- 支持聊天、结构化输出（struct 注解转 JSON schema）、工具调用、图片/PDF 输入
- 覆盖嵌入（含 VoyageAI 上下文感知嵌入）与概率式决策模型
- 推理级别抽象（none–max），各厂商自动映射到自身设置

## 适用场景

- 在多个 LLM 厂商之间切换而不改动业务代码
- 为团队搭建统一的模型访问代理并按 API key 统计用量
- Go 项目中做结构化输出、工具调用或分类/路由类决策任务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: It tries to be a unified interface to interact with LLMs and embedding models.
> L10: Bellman consists of two parts. The library and the service.
> L11: The go library enables you to interact with the different LLM vendors directly while the service,
> L62: The library provides clients for Anthropic, Ollama, OpenAI, VertexAI, VoyageAI, vLLM, TypeSafe and Bellman itself.

## 星数曲线

```mermaid
xychart-beta
    title "modfin/bellman 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 69 --> 72
    line [70, 71, 71]
```

2026-11-06 70 → 2026-12-06 71（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c565e6f79ded` · [字段定义](../../DATASET.md)*
