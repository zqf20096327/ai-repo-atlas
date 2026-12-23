# bhuvan-somisetty/crucible

⭐ 11 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/bhuvan-somisetty/crucible) · [官网](https://bhuvan-somisetty.github.io/crucible/) · 个人维护

**工具调用 LLM agent 的评测框架：沙箱任务+状态评分+安全检查**

以 Python 构建的 agent 评测 harness：将 agent 置于模拟公司环境（数据库、邮件、工单、退款工具），执行 47 个多步任务，事后检查实际数据变更而非仅读取模型输出；提供 14 种终态检查、9 类失败原因标注、Wilson 置信区间与 pass^k 可靠性统计，并内置数据泄漏、违规操作等安全检查与自验证机制（完美 agent 须 47/47）。安装方式为 git clone 源码 pip install，模型经 OpenAI 兼容 API 接入。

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

- 基于终态数据检查的评分：14 种检查覆盖退款金额、邮件内容、数据泄漏与重复操作
- 9 类失败原因标注（provider error、safety violation、loop、hallucinated tool 等）
- 自验证机制：完美 agent 必须全过、do-nothing agent 必须全败，每次推送时检查
- 支持 OpenAI 兼容 API 的多后端（Groq/Gemini/OpenRouter/Cerebras/OpenAI/本地 Ollama）

## 适用场景

- 评测使用工具的 LLM agent 是否真正完成任务而非口头声称
- 检测 agent 在提示注入与违规操作场景下的安全表现
- 对比多次运行的可靠性与每类任务通过率并生成报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **A test track for AI agents.** Crucible checks whether an AI agent that uses tools actually
> L27: |Models|any OpenAI-compatible API: Groq, Gemini, OpenRouter, Cerebras, OpenAI, or a local Ollama model|
> L93: |Calling the AI models|httpx, using the OpenAI-compatible chat API with tool calling|

## 星数曲线

```mermaid
xychart-beta
    title "bhuvan-somisetty/crucible 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5 --> 12
    line [6, 8, 11, 10, 11, 11]
```

2026-12-12 6 → 2026-12-23 11（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8a8d031615a5` · [字段定义](../../DATASET.md)*
