# Prism-Shadow/model-message-stream-protocol

⭐ 128 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Prism-Shadow/model-message-stream-protocol) · [官网](https://mmsp.penguin.ooo/) · 组织维护

**统一的 LLM 接入 SDK：一套接口调用多厂商模型并内置追踪**

MMSP 提供 Python 与 TypeScript SDK，通过统一的 UniConfig/UniMessage/UniEvent 消息格式与流式语法接入多家模型厂商，模型切换零代码改动。提供 AutoLLMClient 主类，支持有状态/无状态流式调用、多步工具调用中的交错思考处理，以及通过单个 trace_id 参数实现无需数据库的执行追踪。内置模型注册表列出模型变体、厂商与定价，支持自定义兼容端点接入 1000+ 在线与本地模型，并为编码助手提供 SKILL 文件。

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

- AutoLLMClient 零代码切换不同 LLM，支持 12 种 client_type
- 内置观测：单个 trace_id 参数即可审计 LLM 执行
- 统一流式协议：delta/stop 事件与 usage_metadata 用量统计
- 内置模型注册表支持按 CNY/USD 查询模型、厂商与定价

## 适用场景

- 在同一套代码中跨多家厂商调用 LLM 并随时切换模型
- 为跨模型 agent 开发提供统一消息与流式接口
- 给 LLM 调用加上 trace_id 做调试与审计追踪
- 让编码助手按 SKILL 文件正确使用该 SDK 生成代码

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L16: MMSP, the Model Message Stream Protocol, takes the per-provider differences off a developer's mind: one message for
> L38: Switch different LLMs with **zero code changes** and **no performance loss**.

## 星数曲线

```mermaid
xychart-beta
    title "Prism-Shadow/model-message-stream-protocol 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-03", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 123 --> 129
    line [125, 124, 125, 126, 127, 128, 128]
```

2026-11-20 125 → 2026-12-19 128（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `10191e6d6a3f` · [字段定义](../../DATASET.md)*
