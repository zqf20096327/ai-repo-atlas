# MoonshotAI/Kimi-Vendor-Verifier

⭐ 218 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/MoonshotAI/Kimi-Vendor-Verifier) · 组织维护 · 中文 README

**验证 Kimi 模型供应商部署是否达到精度与 API 功能要求的评测工具**

Kimi Vendor Verifier 对各供应商部署的 Kimi 模型做两类验证：基于 inspect-ai 的基准评测（OCRBench、MMMU Pro Vision、BEAM 1M 长上下文、DeepSWE 多步工具使用）以及直接调用 chat-completions API 的独立 pytest 校验，覆盖参数约束、工具调用 JSON schema、畸形请求拒绝、K3 特性契约与 prompt_tokens 计数核对。README 公布各供应商的基准得分表。安装通过 uv sync 完成，需配置 KIMI_API_KEY 与 KIMI_BASE_URL 环境变量；MSJS 相关检查对未对齐的开源部署会报错。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 inspect-ai 的基准评测与独立 pytest 校验两条验证路径
- 覆盖 API 参数约束、工具调用 schema、畸形请求拒绝与 token 计数核对
- 公布 Moonshot 及多家供应商部署的基准得分表
- 支持 kimi 与 opensource（vLLM/SGLang/KTransformers）两种 think-mode

## 适用场景

- 上线前核验供应商部署的 Kimi 模型精度是否达标
- 回归测试供应商 API 的工具调用与参数约束行为
- 核对供应商上报的 prompt_tokens 用量准确性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Kimi Vendor Verifier (KVV) verifies whether a vendor deployment meets Kimi model accuracy and API feature requiremen
> L87: Before running benchmarks, complete the API parameter, tool-call schema, K3 feature, and prompt-token pre-flight ch

## 星数曲线

```mermaid
xychart-beta
    title "MoonshotAI/Kimi-Vendor-Verifier 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 182 --> 221
    line [185, 198, 200, 201, 202, 205, 209, 210, 211, 212, 213, 214, 216, 217, 218, 218]
```

2026-11-07 185 → 2026-12-07 218（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `eff61f14828c` · [字段定义](../../DATASET.md)*
