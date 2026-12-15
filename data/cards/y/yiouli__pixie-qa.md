# yiouli/pixie-qa

⭐ 10 · HTML · MIT · 推送 2026-04-22 · [GitHub](https://github.com/yiouli/pixie-qa) · 个人维护

**让编码 Agent 按评估驱动开发循环改进 AI 应用质量的技能**

Pixie-QA 是一个安装到编码 Agent（如 Claude Code、Cursor）上的 skill 包，让 Agent 对用户的 AI 应用执行评估→分析→实现的迭代循环。其流程为 6 步：分析代码库定义评估标准、在数据边界加 wrap() 埋点、构建可运行适配器（真实执行应用代码路径与 LLM 调用）、定义评估器（LLM-as-judge 与确定性检查）、构建测试数据集、运行 pixie test 并产出分析与行动计划。本地运行，数据不出代码库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 步流水线：分析应用→埋点→构建 Runnable→定义评估器→建数据集→运行分析
- 评估器支持 LLM-as-judge、确定性检查与自定义评分函数
- wrap() 埋点注入受控输入，不改变应用逻辑，不 mock LLM 调用
- 本地运行于用户代码库内，数据保持私密

## 适用场景

- 为 AI 功能建立可持续迭代的评估流水线
- 让编码 Agent 自动定位并修复 AI 输出质量问题
- 避免引入外部 evals 平台的同时获得可执行的改进建议

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: Pixie-QA is an agent skill that let your coding agent to systematically improve the quality of your AI application w
> L26: The skill guides your coding agent (Claude Code, Cursor, GitHub Copilot, etc.) through a 6-step pipeline:

## 星数曲线

```mermaid
xychart-beta
    title "yiouli/pixie-qa 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-15"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-15 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `2e005bb94986` · [字段定义](../../DATASET.md)*
