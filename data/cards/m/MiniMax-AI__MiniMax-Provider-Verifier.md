# MiniMax-AI/MiniMax-Provider-Verifier

⭐ 56 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Provider-Verifier) · 组织维护 · 中文 README

**验证第三方 MiniMax M2 部署是否正确可靠的评测工具**

MiniMax 官方提供的验证工具：以 JSONL 测试集向各 Provider 端点并发请求，输出工具调用行为、Schema 正确性、错误式推理率、语言遵循率等指标及聚合摘要，并给出各指标的参考阈值（如 ToolCalls 触发相似度 ≥98%）与官方部署基线结果。面向使用或托管开源 M2 系列模型的部署方与集成方。通过仓库内 verify.py 脚本运行，需提供模型名、base-url 与 API key。README 未提供 pip/docker 安装方式。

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

- 7 类量化指标：Query-Success-Rate、ToolCalls-Match-Rate、Schema-Accuracy、Trigger Similarity 等
- 各指标给出参考阈值与错误模式说明（如仅输出推理无最终答案）
- 提供官方部署基线结果与多批次历史评测数据
- verify.py 支持并发、重试、超时与 extra-body 解码参数注入

## 适用场景

- 部署/代理 M2 模型后核验工具调用与 Schema 行为是否与官方一致
- 排查解码参数（如 top-k、JSON key 重排）导致的部署配置错误
- 对比自有部署与官方基线在各指标上的差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **MiniMax-Provider-Verifier** offers a rigorous, vendor-agnostic way to verify whether third-party deployments of th
> L149: `verify.py` runs the validation pipeline against a JSONL test set (each line is an entire request body), issues re

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Provider-Verifier 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-21", "2026-11-22", "2026-11-25", "2026-12-06"]
    y-axis "stars" 51 --> 57
    line [52, 53, 54, 55, 56, 56]
```

2026-11-06 52 → 2026-12-06 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d4b8addd24b2` · [字段定义](../../DATASET.md)*
