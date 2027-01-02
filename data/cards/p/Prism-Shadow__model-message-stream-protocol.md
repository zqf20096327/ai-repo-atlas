# Prism-Shadow/model-message-stream-protocol

⭐ 128 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Prism-Shadow/model-message-stream-protocol) · [官网](https://mmsp.penguin.ooo/) · 组织维护 · 中文 README

**统一多厂商 LLM 调用接口的 Python/TS SDK，零代码切换模型**

MMSP 是一个 SDK 与协议层，为 Python 和 TypeScript 提供统一的消息格式与流式语法（UniConfig/UniMessage/UniEvent），通过 AutoLLMClient 按模型 id 或 client_type 调用不同厂商与网关的端点。内置模型注册表（list_supported_models，含定价）、thinking_level 映射、trace_id 单参数的可执行追踪，以及多步工具调用中交错思考的处理。提供面向 Codex/Claude Code 的 skill 文件，供编码 agent 在生成代码时正确使用 MMSP。面向需要在多个 LLM 间切换的 agent 开发者。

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

- AutoLLMClient 零代码更改切换模型，覆盖官方客户端与统一协议客户端
- 统一消息/流式事件模型（UniMessage/UniEvent），处理多步工具调用的交错思考
- 单 trace_id 参数实现 LLM 执行追踪，无需数据库
- 内置模型注册表 list_supported_models，含厂商、定价（USD/CNY）

## 适用场景

- 在多个 LLM 提供商之间切换而不改业务代码
- 调试与审计 agent 的多步工具调用执行过程
- 通过统一协议客户端接入自定义兼容端点（含本地 vLLM）

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Integrate every model the same way, and keep one API in your head instead of one per provider.**
> L16: MMSP, the Model Message Stream Protocol, takes the per-provider differences off a developer's mind: one message for
> L72: `AutoLLMClient` takes a model id and an optional `client_type`. An **official client** speaks its vendor's own API 

## 星数曲线

```mermaid
xychart-beta
    title "Prism-Shadow/model-message-stream-protocol 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-15", "2026-12-18", "2027-01-02"]
    y-axis "stars" 124 --> 129
    line [125, 126, 127, 128, 128]
```

2026-12-04 125 → 2027-01-02 128（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `cd8ddf7f67e9` · [字段定义](../../DATASET.md)*
