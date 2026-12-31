# agentjido/req_llm

⭐ 617 · Elixir · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/agentjido/req_llm) · [官网](https://jido.run/ecosystem/req_llm) · 组织维护

**Elixir 应用的统一 LLM 客户端库，多提供商一套接口**

基于 Req 与 Finch 构建的 Elixir 客户端库，用于调用大模型 API。将各提供商各自的请求格式、认证、流式协议与用量报告封装为同一组函数与响应结构。提供文本生成、流式输出、schema 校验的结构化输出、工具调用、图像与视频生成、评估模型等能力。模型元数据（定价、上下文限制、能力）来自 LLMDB 依赖目录，并按 90 天新鲜度窗口记录各模型的验证支持层级。无 Jido 依赖；跨交互的 Agent 编排由宿主应用负责。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一调用形态与响应结构，含用量与估算成本
- 流式输出带 usage 与 finish reason
- schema 校验的结构化数据生成与工具调用
- 专用 provider 模块与共享目录网关两条接入路径

## 适用场景

- 在 Elixir 应用中以同一代码调用多个 LLM 提供商
- 通过 Ollama/LM Studio/vLLM 离线调用本地模型
- 生成带 schema 校验的结构化数据
- 生成图像与视频并轮询任务结果

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: ReqLLM is a client library for Elixir applications that call large language
> L13: Ollama and other providers behind one set of functions built on Req and Finch,
> L122: ReqLLM gets model metadata from LLMDB and sends each request through one of

## 星数曲线

```mermaid
xychart-beta
    title "agentjido/req_llm 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 612 --> 619
    line [613, 614, 615, 614, 616, 617, 618, 617, 617]
```

2026-12-02 613 → 2026-12-31 617（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bcf1d9ac2e0a` · [字段定义](../../DATASET.md)*
