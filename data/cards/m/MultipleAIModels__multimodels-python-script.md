# MultipleAIModels/multimodels-python-script

⭐ 122 · MIT · 推送 2026-12-16 · [GitHub](https://github.com/MultipleAIModels/multimodels-python-script) · [官网](https://www.ablitmodels.com) · 组织维护

**开发者通过统一 API 调用多家 LLM 的 Python 示例集**

ablitmodels 统一 AI API 平台的可运行 Python 示例仓库：复用官方 openai/anthropic 包，仅改 base URL 与 key 即可访问 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。提供 6 个示例脚本（聊天、流式、列模型、多轮、工具调用、Anthropic Messages）。需 Python 3.8+ 与平台 API key，按 token 计费，新 key 有试用额度。另提供 abliterated（去除拒答行为）模型系列。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容接口，改 base URL 与 key 即接入
- 支持 Anthropic Messages 与 OpenAI 两种 API 格式，模型 id 通用
- 6 个带注释示例：流式、工具调用、多轮对话、async 并发
- 提供 abliterated 去拒答模型（GLM 5.3、DeepSeek V4.1）

## 适用场景

- 用一个 key 在 Python 项目中切换多家 LLM
- 为 AI Agent 应用接入工具调用与流式输出
- 在 VS Code 的 Cline/Continue/Roo Code 中接入自有 API
- 获取去除拒答行为的模型用于虚构写作与安全研究

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Runnable **Python** examples for the ablitmodels API,
> L149: AblitModels is a unified AI API platform that gives developers access to multiple AI models through one API.

## 星数曲线

```mermaid
xychart-beta
    title "MultipleAIModels/multimodels-python-script 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 132
    line [13, 29, 47, 57, 75, 82, 89, 99, 98, 96, 112, 122]
```

2026-12-10 13 → 2026-12-24 122（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `44f935813abe` · [字段定义](../../DATASET.md)*
