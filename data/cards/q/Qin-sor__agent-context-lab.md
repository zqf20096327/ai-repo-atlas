# Qin-sor/agent-context-lab

⭐ 41 · Python · 推送 2026-10-28 · [GitHub](https://github.com/Qin-sor/agent-context-lab) · 个人维护 · 中文 README

**量化 coding agent 上下文管理代价的消融实验 harness**

一个纯标准库实现的最小 coding-agent harness，附多组可复现消融实验：对比 full/compact/compact_clear 三种上下文策略对约束存活率与 token 成本的影响，配 default-FAIL verifier 拦截虚假完成，以及 KV-cache 前缀设计与 compaction 对缓存命中的测量。文本层探针 + 行为层检查器的双层测量是核心机制；README 明示任务规模小、无网络隔离等局限，结论外推需谨慎。适合研究 agent 上下文工程的开发者复现与扩展实验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种上下文策略（full/compact/compact_clear）的可量化对照实验
- 文本层探针 + 行为层检查器的双层约束测量
- default-FAIL verifier：完成声明不算证据，按产物/重算/测试/审计验收
- KV-cache 前缀实验：易变信息位置对缓存命中率的影响（21% vs 90%）

## 适用场景

- 测量 compaction 对 agent 长任务指令保持的破坏程度
- 为 agent harness 设计 default-FAIL 完成验收机制
- 评估 KV-cache 前缀设计对 LLM API 成本的影响
- 复现或扩展上下文管理策略的消融研究

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3: 一个**最小 coding-agent harness + 上下文管理消融实验**：量化回答一个问题——
> L11: **最小 harness**（`harness/`，纯标准库、零第三方依赖）：
> L72: 把长程实践中的双 Agent 监督协议泛化成可插拔组件 `harness/verifier.py`：**完成声明不算证据**，每条证据默认判失败，只用可观测证据（产物检查 / 从输入独立重算 / 测试重跑 / 工具调用审计），不接

## 星数曲线

```mermaid
xychart-beta
    title "Qin-sor/agent-context-lab 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-13 41 → 2026-12-12 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `56e0a55283b3` · [字段定义](../../DATASET.md)*
