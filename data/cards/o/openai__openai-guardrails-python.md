# openai/openai-guardrails-python

⭐ 283 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/openai/openai-guardrails-python) · [官网](https://guardrails.openai.com) · 组织维护

**给 LLM 应用加输入/输出安全合规检查的 Python 库**

OpenAI Guardrails 的 Python 实现，包装 OpenAI Python 客户端，在调用层对输入与输出执行可配置校验，触发 tripwire 时拦截请求；与 OpenAI Agents SDK 通过 GuardrailAgent 集成。内置 12 类检查：关键词过滤、竞品提及、内容审核、URL 白/黑名单、密钥泄露、PII、幻觉检测、越狱与提示注入检测、NSFW、跑题、自定义提示检查。另提供基于标注数据集的评估命令，量化各检查的触发表现。需 Python 3.11+，调用付费 OpenAI API，费用由开发者承担。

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

- 包装 OpenAI 客户端，用 GuardrailsOpenAI 替换 OpenAI 即接入校验
- 12 类内置检查（PII、越狱、提示注入、幻觉检测、密钥泄露等）
- 与 OpenAI Agents SDK 集成，支持输入/输出与工具检查
- 基于标注数据集的 guardrail 评估与基准命令

## 适用场景

- 上线前为 LLM 应用加 PII 与密钥泄露拦截
- 用标注数据集评估 guardrail 配置的触发表现
- 为 Agents SDK agent 加输入/输出安全检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Add configurable safety and compliance checks to LLM applications. OpenAI Guardrails wraps the OpenAI Python client 
> L48: Use `GuardrailAgent` with the OpenAI Agents SDK. This example uses the same config file and API key as the quicksta

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-guardrails-python 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 268 --> 284
    line [269, 270, 271, 272, 273, 275, 277, 278, 279, 280, 281, 282, 283, 283]
```

2026-11-27 269 → 2026-12-26 283（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `851d70a870f2` · [字段定义](../../DATASET.md)*
