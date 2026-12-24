# NUS-Program-Verification/AutoRocq

⭐ 40 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/NUS-Program-Verification/AutoRocq) · 组织维护

**面向程序验证的 Rocq 定理证明 LLM Agent**

AutoRocq 是运行于 Rocq（原 Coq）9.0.0 之上的 agent 式定理证明器：LLM 通过 CoqPyt 与 Rocq 证明助手实时交互，在 plan/tactic/context_search 工具循环中开发证明直至目标闭合。提供自动证明与交互 REPL 两种模式，后者支持单步执行、注入自然语言 hint、手工添加 tactic 与回滚。附带 AutoRocq-bench 基准（SV-COMP 与 Linux 内核断言提取的 701 条 Rocq 证明义务）及论文结果复现脚本。安装依赖 Python pip 与 opam，也提供 Dockerfile 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 经 CoqPyt 与 Rocq 实时交互的自动证明循环
- 交互 REPL：单步、hint 注入、手工 tactic、回滚与证明树展示
- AutoRocq-bench 基准含 701 条来自 SV-COMP 与 Linux 内核的定理
- 通过 LiteLLM 接入多家模型

## 适用场景

- 为 C 程序验证任务生成的 Rocq 证明义务自动构造证明
- 与 agent 协同逐步开发 Rocq 证明并注入提示
- 复现 FSE 2026 论文中的实验结果

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L7: This repository contains the source code of AutoRocq, an agent prover in Rocq (formerly Coq) 9.0.0.
> L18: where the LLM interacts with the Rocq proof assistant (via CoqPyt) in real time to develop a proof.
> L9: To discharge a formally stated theorem in Rocq, the agent runs in the following loop:

## 星数曲线

```mermaid
xychart-beta
    title "NUS-Program-Verification/AutoRocq 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-25 40 → 2026-12-24 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b66506012a3d` · [字段定义](../../DATASET.md)*
