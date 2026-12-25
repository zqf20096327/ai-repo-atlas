# openai/openai-guardrails-js

⭐ 122 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-guardrails-js) · [官网](https://guardrails.openai.com) · 组织维护

**给 OpenAI TS/JS 应用加可配置输入输出安全检查的库**

OpenAI 官方的 TypeScript/JavaScript Guardrails 库（Preview），包装 OpenAI JS/TS 客户端，为 responses.create() 与 chat.completions.create() 调用添加可配置的输入/输出检查，支持 preflight、input、output 三阶段与 tripwire 拦截。内置 Moderation、PII 检测、URL 过滤、幻觉检测、越狱与提示注入检测、偏离题检测、自定义 Prompt 检查等，并提供 CLI 对标注数据集计算 precision/recall/F1。需要 Node.js 22.13+ 或 24+，调用付费 OpenAI API。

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

- 包装 OpenAI 客户端，支持 responses.create 与 chat.completions.create
- 内置 8 类检查：Moderation/PII/URL 过滤/幻觉/越狱/提示注入/偏离题/自定义
- CLI 对标注数据集评测 precision、recall、F1
- 集成 Agents SDK、Azure OpenAI 与本地模型，支持流式

## 适用场景

- 拦截含敏感内容或提示注入的用户输入
- 返回前检查模型输出中的 PII 与幻觉
- 用标注数据集评估 guardrail 配置的准确率与召回率

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Add configurable input and output checks to your OpenAI applications. Guardrails wraps the OpenAI JavaScript/TypeScr
> L36: - Agents SDK: create an agent with `await GuardrailAgent.create(...)`.

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-guardrails-js 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 114 --> 123
    line [115, 116, 117, 119, 121, 122, 121, 122, 122]
```

2026-11-26 115 → 2026-12-25 122（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ae4fc5925672` · [字段定义](../../DATASET.md)*
