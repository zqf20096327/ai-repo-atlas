# MiniMax-AI/MiniMax-Provider-Verifier

⭐ 56 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Provider-Verifier) · 组织维护 · 中文 README

**验证第三方 MiniMax M2 部署正确性与可靠性的评测工具包**

由 MiniMax 提供的验证工具包，用于检验第三方对 Minimax M2 系列模型的部署是否正确可靠。它通过 JSONL 测试集并发发请求，输出查询成功率、工具调用匹配率、Schema 准确率、触发相似度、仅推理错误率、语言遵循率与场景检查通过率等指标，并给出参考阈值（如 ToolCalls-Match-Rate ≈98%、Error-Only-Reasoning-Rate 应为 0%）。README 附带多个模型版本按月更新的评测结果表，以官方平台部署为基线。支持增量重跑与 pass@10 批量测试。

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

- 7 类量化指标：查询成功率、工具调用匹配率、Schema 准确率、触发相似度等
- 以官方 MiniMax 平台部署为基线的触发相似度 F1 对比
- 提供参考阈值解释供应商部署表现（如仅推理输出率应为 0%）
- 支持 --incremental 增量重跑与 pass@10 批量测试脚本

## 适用场景

- 验证我从 OpenRouter/自建 vllm 等渠道接入的 M2 部署是否行为正确
- 排查工具调用格式错误或仅输出推理无结果的部署问题
- 用 pass@10 批量测试获取有统计意义的指标

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **MiniMax-Provider-Verifier** offers a rigorous, vendor-agnostic way to verify whether third-party deployments of th
> L144: `verify.py` runs the validation pipeline against a JSONL test set (each line is an entire request body), issues re

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Provider-Verifier 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-21", "2026-11-22", "2026-11-25", "2026-12-01"]
    y-axis "stars" 51 --> 57
    line [53, 52, 53, 54, 55, 56, 56]
```

2026-10-29 53 → 2026-12-01 56（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b23f812c24b2` · [字段定义](../../DATASET.md)*
