# AegeanWorks/Forgebench

⭐ 4 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/AegeanWorks/Forgebench) · 个人维护

**面向模型修改的快速推理与编码基准工具**

Forgebench 是一个针对模型编辑的公开推理与编码基准：用户提交一次修改后，工具在 60 秒内（55 秒 watchdog，60 秒硬上限）给出经核验的判定结果。核心流程为 Gate-0 校验、带 floor kill 的 stage-1 筛选，再运行完整切片，结果写入 ledger 与 JSON。核心仅依赖 Python 3.10+ 标准库，真实模型运行需另行部署 OpenAI 兼容的本地模型服务。提供 run/qualify/baseline/bakeoff/board/ledger/train/harvest 等命令及 AIKit 集成命令。许可为个人使用免费的 Aegean License，商业使用需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 秒内输出模型修改的核验判定（55s watchdog + 60s 硬上限）
- 核心仅依赖 Python 3.10+ 标准库
- 提供 run/qualify/baseline/bakeoff/board/ledger/train/harvest 等子命令
- 提供 AIKit 集成命令（status/check/fix/resume）

## 适用场景

- 对模型修改做快速回归验证
- 在候选修改间进行 baseline 与 bakeoff 对比
- 维护运行台账并生成看板

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Lightning-fast public reasoning and coding benchmark for model edits: apply an edit and get a verified verdict in un
> L15: - **Fast loop**: `python -m forgebench run --slice <items.jsonl> --spec <spec.json> --baseline <outcomes.json> --le

## 星数曲线

```mermaid
xychart-beta
    title "AegeanWorks/Forgebench 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-27", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-20 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `48af3d145910` · [字段定义](../../DATASET.md)*
