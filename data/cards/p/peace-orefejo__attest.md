# peace-orefejo/attest

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/peace-orefejo/attest) · [官网](https://pypi.org/project/agent-attest/) · 个人维护

**面向 AI agent 的证据核验式评估库与 CLI**

attest 是开源 Python 库与 CLI，用于 AI agent 评估：将 agent 回答中的每条声明与其工具实际返回的记录对照，检查工具调用是否越权、工具输出是否含提示注入、行为是否偏离系统提示，输出 pass/review/block 判定，所有命令打印 JSON。评分模型只看声明与证据、不看 agent 推理过程；`attest stats` 以 95% 置信区间区分真实改进与噪声。限制：信任 run 记录真实且完整；声明核查需 API key。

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

- 逐条声明对照工具实际输出，非整体性 LLM judge 打分
- 五类检查：faithfulness、工具使用、提示注入、角色遵循、自定义策略
- `attest stats` 输出带 95% 置信区间通过率
- 提供 GitHub Action 代码评审模式，仅发布有证据支撑的评论

## 适用场景

- 评估工具调用型 agent 的回答是否有真实证据支撑
- 扫描工具输出中的隐藏提示注入指令
- 在 CI 中以 GitHub Action 评审 AI code reviewer 的输出
- 用置信区间区分评测指标的波动与真实提升

## 场景标签

`模型评测` `代码审查` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L16: attest is an open-source Python library and CLI for **AI agent evaluation**. It checks a
> L20: maps to a pass, review or block verdict, and every command prints JSON.

## 星数曲线

```mermaid
xychart-beta
    title "peace-orefejo/attest 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-02 20 → 2026-12-31 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `409a952bbbf0` · [字段定义](../../DATASET.md)*
