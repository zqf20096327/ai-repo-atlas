# Juggernaut0825/weaklabel-audit

⭐ 3 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Juggernaut0825/weaklabel-audit) · 个人维护

**用少量人工复核审计 LLM 标注，再据此评估模型**

一个命令行工具（另提供 MCP server 与 agent skill）：让三个 LLM 对每条自由文本报告按四状态提示打标，多数投票后按分歧与不确定性分层，人工全量复核前几层，再随机抽样审计剩余标签并用 Poisson 区间估计残留错误，最后以修正标签计算模型指标并给出误差区间。核心仅依赖 numpy/scipy，标注需用户自备任意 OpenAI 兼容端点；README 自述为研究原型，验证仅基于 Open-I 一个数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三 LLM 标注 + 多数投票 + 六层分级，分歧层全量人工复核
- 随机抽样审计 + Poisson 区间估计未复核标签中的残留错误
- 提供 CLI、MCP server（9 个工具）与 agent skill 三种使用方式
- MCP 工具只返回计数与文件路径，报告文本不进入客户端模型上下文

## 适用场景

- 有人工标注前评估模型在自由文本报告上的指标
- 在医疗影像报告等场景量化 LLM 标注的误差残留
- 让 agent 通过 MCP 工具驱动标注审计流程

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Trustworthy model evaluation from LLM-derived labels, for a few hours of human review.
> L122: Python 3.10 or newer. The core needs only `numpy` and `scipy`. The `mcp` extra is needed only
> L202: ## Use it from an agent

## 星数曲线

```mermaid
xychart-beta
    title "Juggernaut0825/weaklabel-audit 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `31a6c1472c5a` · [字段定义](../../DATASET.md)*
