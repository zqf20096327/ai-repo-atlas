# AreevAI/areev

⭐ 29 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/AreevAI/areev) · [官网](https://areev.ai/store) · 组织维护

**构建垂直业务 AI 产品的开源引擎：记忆+工作流+人工审批**

Areev Core 是面向特定业务工作流（发票处理、对账、单据审核等）构建 AI 产品的开源引擎，以 Python/TypeScript/Rust 库、CLI 与 MCP 服务器形式提供。核心机制包括：内容寻址存储的持久记忆与向量检索、CAL 上下文组装语言（token 预算内装配模型上下文）、 pseudonymization 隐私策略、带审批/回滚的治理化改进循环，以及从执行轨迹导出训练语料的模型调优流程。MIT/Apache-2.0 双许可，本地运行无需 Areev 账号；示例使用合成数据与 mock 集成，无需模型 key。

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

- CAL 上下文组装语言：token 预算、优先级与可保存查询
- 带证据的改进循环：提案→评估→审批→应用/回滚
- 伪名化出入口策略与本地 rehydration 映射
- 支持 MCP 连接，嵌入 Python/TypeScript/Rust

## 适用场景

- 为某个行业工作流（如发票入账）构建带记忆的 AI 产品
- 让 agent 运行中的敏感数据在发给模型前被伪名化
- 把 agent 执行轨迹导出为训练语料并治理 adapter 上线
- 通过 MCP 在 Claude Code 中接入本地记忆库

## 场景标签

`Agent 框架` `Agent 记忆` `工作流自动化` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L7: micro-vertical AI products: software that handles a focused job for a specific
> L13: Embed it in Python, TypeScript/Node, or Rust, or connect through MCP.
> L137: execution. Embed through Python, TypeScript/Node, or Rust; connect agent hosts

## 星数曲线

```mermaid
xychart-beta
    title "AreevAI/areev 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-22", "2026-12-24"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-25 27 → 2026-12-24 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a3ec036bb143` · [字段定义](../../DATASET.md)*
