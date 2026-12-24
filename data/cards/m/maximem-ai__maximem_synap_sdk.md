# maximem-ai/maximem_synap_sdk

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/maximem-ai/maximem_synap_sdk) · [官网](https://www.maximem.ai/synap) · 组织维护

**为生产级 AI agent 提供跨会话记忆与上下文管理的 SDK**

Synap 是面向 AI agent 的记忆与上下文管理层，提供 Python 与 JS SDK、24 个 agent 框架集成包及 MCP server。机制包括预取式检索（自称 ~15ms P50）、跨会话实体解析、时间衰减权重、撤回式遗忘处理、四级租户作用域（client/customer/user/conversation）。SDK 连接托管云服务运行，本仓库为 Apache 2.0，核心 SDK 及部分集成包为 MIT，需 API key，本地无服务端。附带开源评测 harness 可复现 LongMemEval 与 LoCoMo 结果并对比 Mem0/Zep/Supermemory。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python + JS SDK 与 24 个 agent 框架集成包
- MCP server 为无代码/低代码 agent 提供四个记忆工具
- 四级作用域记忆层级（client/customer/user/conversation）
- 开源评测 harness，发布 LongMemEval 全部 500 题的检索与判定结果

## 适用场景

- 为多轮对话 agent 添加跨会话记忆
- 语音 agent 需要低延迟预取上下文
- B2B 多租户 SaaS 中按客户/用户隔离记忆
- 复现并对比不同记忆方案的基准成绩

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L21: Synap gives your agents memory that lasts across conversations, sessions and devices. It scores **95.6% on LongMemE
> L102: The SDK connects to the hosted Synap cloud service, so you'll need an API key. There's no local server to run: mem
> L159: Installable packages, not code snippets. Deep framework surfaces with callbacks, graph nodes, retrievers, memories

## 星数曲线

```mermaid
xychart-beta
    title "maximem-ai/maximem_synap_sdk 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 80 --> 84
    line [81, 83, 83]
```

2026-11-25 81 → 2026-12-24 83（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `afc139be176e` · [字段定义](../../DATASET.md)*
