# kiteretsu903/schemashift

⭐ 51 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kiteretsu903/schemashift) · 个人维护

**给开发者测试工具调用 Agent 的有状态模拟与评测框架**

SchemaShift 是一个工具调用 Agent 的测试与安全防护框架：通过 ApiProfile 模式映射将测试引擎与具体厂商 API 解耦，可在模型写入前拦截非法调用，按精确结果状态打分，离线回放保存的会话记录，并测量真实流式延迟。附带的案例研究对 Qwen3-4B 做微调用于快速工具调用，所有基准回放、成本与延迟数字可在本地复现，无需 API key 或 GPU。不同领域可通过子类化 GuardedSchemaShiftEnvironment 自定义状态与安全规则。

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

- ApiProfile 模式映射使测试引擎可切换到不同伙伴 API 的工具与字段名
- 写入前安全防护拦截非法调用，按精确结果状态评分
- 保存的会话可离线回放，本地复现全部评测数据（无需 API key/GPU）
- 流式请求真实 TTFT 延迟测量（单流与 8 并发）

## 适用场景

- 在接入伙伴真实 API 前，用映射后的模拟环境测试 Agent 的工具调用
- 拦截模型非法写入，避免测试污染真实状态
- 评估微调后的本地模型在未见过的 API 工作流上的准确率与延迟
- 离线复现基准结果并重新生成图表

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **An extensible simulator and safety guard for testing tool-calling agents**
> L7: Testing multi-turn agents with LLM judges or static mocks misses silent bad writes, breaks when partner APIs rename 
> L9: To test the harness in practice, we fine-tuned Qwen3-4B (non-reasoning) for fast tool calling. SchemaShift caught a 

## 星数曲线

```mermaid
xychart-beta
    title "kiteretsu903/schemashift 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 11 --> 54
    line [14, 15, 20, 27, 33, 36, 39, 46, 50, 51, 51]
```

2026-12-18 14 → 2027-01-01 51（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4c0a85b8be32` · [字段定义](../../DATASET.md)*
