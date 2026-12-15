# KaelLee335/agent-evaluation-platform

⭐ 66 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/KaelLee335/agent-evaluation-platform) · 个人维护 · 中文 README

**面向 tool-calling agent 的黑盒评测平台**

将待测 agent 视为黑盒，用可复现用例集评测其工具调用、事实陈述、状态一致性与结论边界，并把每条 trace 存入 SQLite 以支持重放与逐行比对。核心机制是确定性评分器（工具/参数/状态/约束四个独立维度）加可选的 LLM judge 第二意见（不改变确定性分数）；内置回归门禁、反事实测试、坏例自动分类与成对比较。通过 pip 源码安装，CI 离线运行，真实模式需本地 V2 服务与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四维独立评分：tool_selection_and_arguments_match、state_match、required_facts/forbidden_claims、failure_taxonomy
- trace 存 SQLite 支持重放复评，回归门禁集成进 CI
- 可选 LLM judge 只作第二意见，不改变确定性判定
- 边界用例集：空结果、注入、越权工具、超时重试等 8 个边缘案例各配反事实测试

## 适用场景

- 为 tool-calling agent 建立可复现的基准评测集
- 在 CI 中用回归门禁拦截 agent 行为退化
- 诊断失败原因属于模型、路由还是数据
- 对答案与内部状态矛盾的坏例做自动分类与人工修正导出

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: An independent agent evaluation platform: it treats the agent under test as a black box and uses a reproducible case
> L20: |Is a fact-complete answer necessarily good?|An optional LLM judge gives a second opinion in its own field and neve
> L31: After changing case definitions you must recompute `regression_deterministic.json`; otherwise `--verify` reports st

## 星数曲线

```mermaid
xychart-beta
    title "KaelLee335/agent-evaluation-platform 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 13 --> 73
    line [18, 66, 67, 68, 66, 66]
```

2026-12-07 18 → 2026-12-15 66（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `09f6955260a3` · [字段定义](../../DATASET.md)*
