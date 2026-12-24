# Prism-Shadow/model-message-stream-protocol

⭐ 128 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Prism-Shadow/model-message-stream-protocol) · [官网](https://mmsp.penguin.ooo/) · 组织维护 · 中文 README

**统一 1000+ LLM 的 SDK：一套消息与流式接口免改代码切换模型**

MMSP 提供 Python 与 TypeScript SDK，以统一消息格式（UniMessage）、统一配置（UniConfig）与统一流式事件语法（UniEvent）封装多家模型供应商的 API 差异；AutoLLMClient 通过 model id 与可选 client_type 调用官方或兼容协议客户端，支持有状态/无状态流式响应、多步工具调用中的交错思考处理，并可通过单个 trace_id 参数输出 LLM 执行追踪。面向跨模型开发 agent 的开发者，提供 PyPI/npm 安装及面向 Codex/Claude Code 的 skill 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AutoLLMClient 零代码变更切换 LLM，提供有状态/无状态流式接口
- 统一消息/事件模型（UniMessage/UniEvent）覆盖文本、图像、音频、工具调用等内容项
- 单 trace_id 参数实现 LLM 执行追踪，无需数据库
- stop 事件返回分桶 token 用量（cached/prompt/thoughts/response）

## 适用场景

- 开发需要在多个 LLM 供应商间切换的 agent
- 为 LLM 调用添加轻量级执行追踪与审计
- 通过兼容协议客户端接入 OpenRouter、SiliconFlow、vLLM 等网关与本地端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Integrate every model the same way, and keep one API in your head instead of one per provider.**
> L70: `AutoLLMClient` takes a model id and an optional `client_type`. An **official client** speaks its vendor's own API 
> L89: `client_type` may be omitted when the model id starts with a known family (`gpt-`, `text-embedding-`, `claude-`, `g

## 星数曲线

```mermaid
xychart-beta
    title "Prism-Shadow/model-message-stream-protocol 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-24"]
    y-axis "stars" 123 --> 129
    line [124, 125, 126, 127, 128, 128]
```

2026-11-25 124 → 2026-12-24 128（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1e8a76534ac3` · [字段定义](../../DATASET.md)*
