# sebastiancarlos/faaah

⭐ 13 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/sebastiancarlos/faaah) · 个人维护

**把 AI Agent 订阅复用为 OpenAI 兼容本地 API 的代理**

FAAAH 是一个 OpenAI 兼容的本地代理服务器：接收 OpenAI 格式请求后，将其写入队列目录的 .txt 文件，由用户已有的 AI coding agent（Claude Code、opencode 等）读取文件并写出响应，FAAAH 再打包为 OpenAI JSON 返回给客户端。基于 Python http.server 实现，无第三方依赖，支持 tools 参数的多轮工具调用、会话日志、人工兜底回复；可选 embeddings 扩展（spaCy 模型）提供本地向量端点。不支持流式输出，要求 agent 支持按 prompt 创建子代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以纯文本文件协议桥接 OpenAI API 请求与已有 AI agent 订阅
- 支持 OpenAI tools 参数的多轮工具调用与失败重试
- 零依赖实现（Python http.server），308 行代码
- 人工兜底：可直接编辑响应文件代替 agent 输出

## 适用场景

- 用已付费的 coding agent 订阅驱动本地 OpenAI 兼容 API，免购 API key
- 为 GraphRAG 等依赖 OpenAI API 的工具接入本地 agent
- 以文件队列方式调试与审计 LLM 请求/响应

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: FAAAH allows you to reuse your AI Agent subscription as a generic
> L8: OpenAI-compatible local server.
> L13: 1. Instead of sending your prompts to cloud LLM APIs, send them to FAAAH,
> L18: 3. FAAAH then packages the responses into OpenAI-compatible JSON, and returns
> L206: Filesystem As An AI Handler: an OpenAI-compatible proxy backed by an AI agent working over text files.

## 星数曲线

```mermaid
xychart-beta
    title "sebastiancarlos/faaah 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `57794da02698` · [字段定义](../../DATASET.md)*
