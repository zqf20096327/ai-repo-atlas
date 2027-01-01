# kiteretsu903/schemashift

⭐ 51 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kiteretsu903/schemashift) · 个人维护

**多轮工具调用 Agent 的确定性模拟评测框架与 4B 后训练案例**

SchemaShift 提供一个可扩展的模拟器与评测框架，用于多轮 tool-calling Agent：内置多轮工具循环、写操作前置守卫、确定性状态转移评分（不使用 LLM-as-a-Judge）、离线轨迹回放验证、分层配对 bootstrap 置信区间与流式 TTFT/TPOT/TTLT 基准。通过声明式 ApiProfile 可在不改评测代码的情况下适配新的 API 命名约定，也支持子类化扩展到其他业务域。附带的案例研究记录了基于 Qwen3-4B 的五步后训练链（SFT/RGRPO/修复），目标是 unseen API 工作流准确率、通用调用保持与亚 300ms 延迟。README 未见安装命令。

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

- 确定性状态转移评分与写操作前置守卫（无 LLM-as-a-Judge）
- 声明式 ApiProfile 注册新 API 命名约定，无需改评测代码
- 三套冻结评测集：Kestrel-96、Blind-BFCL-160、E76-Latency
- 分层配对 bootstrap（20,000 次抽样）区分真实差异与噪声

## 适用场景

- 评测多轮工具调用 Agent 在未见 API 上的工作流表现
- 检测微调后模型通用 function calling 是否遗忘
- 测量自托管或商用 API 的流式 TTFT/TPOT/TTLT 延迟

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L5: SchemaShift is an extensible, deterministic simulator and evaluation harness for multi-turn tool-calling agents, pai
> L25: The core harness supplies the multi-turn tool loop, preflight mutation guard, deterministic state-transition scorin
> L36: Teams targeting a different business domain (such as billing refunds or order fulfillment) can subclass `GuardedSch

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `9ea893fa9a0d` · [字段定义](../../DATASET.md)*
