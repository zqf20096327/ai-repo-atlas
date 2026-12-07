# ariffazil/arifOS

⭐ 53 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/ariffazil/arifOS) · [官网](https://arif-fazil.com) · 个人维护

**给 AI agent 的独立治理内核：执行前裁决提案并留存审计收据**

arifOS 是面向 AI agent 的模型无关治理平面：在执行前按 F1–F13 宪法底线评估 agent 的行动提案，返回裁决（SEAL/HOLD/VOID 等），保留人类否决权，并以 VAULT999 哈希链收据记录结果。它不是模型、不是 agent 框架、不是执行引擎，强调提案者/裁决者/执行者/见证者角色分离，多个裁决门为确定性 Python 代码（llm_consulted: false）。通过 MCP 服务器提供（pip 安装或托管端点），面向人类、agent、机构三类受众；README 同时公开自我检测与独立审计结果及未验证缺口清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 执行前对 agent 提案按 13 条宪法底线裁决，硬性确定性门不咨询 LLM
- VAULT999 哈希链防篡改审计收据与人类否决权保留
- 通过 MCP 提供 9 个 wire 工具，提供 PyPI 内核与 npm JS 连接器
- README 公开自检状态、独立审计结果与未验证缺口清单

## 适用场景

- 给 MCP agent 加一层执行前安全裁决与审计记录
- 机构需要模型供应商无关的策略底线与审计链
- 为不可逆操作（如退款、删号）设置 HOLD/VOID 人类闸门

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L31: **arifOS is a model-independent authority plane for AI agents.** It evaluates consequential proposals against thirt
> L23: arifOS dihidupkan sebagai pelayan MCP (`pip install arifos`). Bilangan tool, port, dan status lantai ialah fakta ru
> L51: **What arifOS is not:** not an AI model · not an agent framework · not an execution engine (A-FORGE executes) · not

## 星数曲线

```mermaid
xychart-beta
    title "ariffazil/arifOS 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 52 --> 55
    line [54, 53, 53]
```

2026-11-07 54 → 2026-12-07 53（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9da3084ba489` · [字段定义](../../DATASET.md)*
