# maximem-ai/maximem_synap_sdk

⭐ 83 · Python · Apache-2.0 · 推送 2026-11-19 · [GitHub](https://github.com/maximem-ai/maximem_synap_sdk) · [官网](https://www.maximem.ai/synap) · 组织维护

**给生产级 AI agent 提供跨会话记忆与上下文管理的 SDK**

为 AI agent 提供跨对话、跨会话、跨设备持久记忆的 SDK 层，包含 Python 与 JS 包、24 个框架集成包及 MCP 服务器。机制上提供预取式检索（自称 ~15ms P50）、实体解析、时间衰减与遗忘处理、四级多租户作用域（client/customer/user/conversation）。内存引擎运行在托管的 Synap Cloud，需 API key，本地包仅为客户端；评测数据由其开源 harness 复现。核心 Apache 2.0，部分 SDK 包为 MIT。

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
- MCP 服务器以四个工具向无代码 agent 暴露记忆能力
- 开源评测 harness，发布 LongMemEval 全部 500 题的检索与判定结果
- 四级作用域（client/customer/user/conversation）的并行合并 fetch

## 适用场景

- 给客服或语音 agent 加跨会话长期记忆
- 通过 MCP 给 n8n 等无代码工作流接记忆
- B2B 多租户产品中按客户与用户隔离记忆
- 用开源 harness 复现并横向对比记忆方案评测

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: ## The memory layer for production AI agents
> L92: The SDK connects to the hosted Synap cloud service, so you'll need an API key. There's no local server to run: memo
> L222: Give **no-code and low-code agents** (Gumloop, n8n, and any MCP-compatible client) persistent memory with nothing 

## 星数曲线

```mermaid
xychart-beta
    title "maximem-ai/maximem_synap_sdk 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-26", "2026-11-29"]
    y-axis "stars" 76 --> 84
    line [77, 79, 80, 81, 83, 83]
```

2026-10-27 77 → 2026-11-29 83（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `365e1963d6c6` · [字段定义](../../DATASET.md)*
