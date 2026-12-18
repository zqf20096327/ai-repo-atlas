# MultipleAIModels/multimodels-python-script

⭐ 89 · MIT · 推送 2026-12-16 · [GitHub](https://github.com/MultipleAIModels/multimodels-python-script) · [官网](https://www.ablitmodels.com) · 组织维护

**为开发者提供统一 API 接入多家模型并附 Python 示例**

ablitmodels API 的可运行 Python 示例仓库：基于官方 openai 与 anthropic 包，通过更换 base URL 与 key 即可调用 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型，支持流式输出、工具调用与异步客户端。平台还提供移除拒答行为的 abliterated 模型，按 token 计费，并给出在 Cline/Continue/Claude Code 等编程工具中的接入配置。需从 ablitmodels.com 获取 API key。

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

- OpenAI 兼容接口，仅改 base URL 与 key 即可接入
- 提供 OpenAI 与 Anthropic 两种 API 格式，任意模型 id 通用
- 提供 abliterated（移除拒答行为）模型线
- 覆盖聊天、流式、多轮、工具调用等 6 个示例脚本

## 适用场景

- 用一个 API key 在多个模型间切换调用
- 在 FastAPI/Django/Jupyter 等项目中集成 LLM 调用
- 在 Cline/Continue 等编程扩展中配置自定义 API
- 获取去拒答的 abliterated 模型用于创作或安全研究

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L149: AblitModels is a unified AI API platform that gives developers access to multiple AI models through one API.
> L15: ablitmodels is OpenAI-compatible, so you reuse the `openai` package and change
> L78: - **OpenAI** — base URL `https://ablitmodels.com/v1`, `Authorization: Bearer sk-…`.

## 星数曲线

```mermaid
xychart-beta
    title "MultipleAIModels/multimodels-python-script 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 6 --> 96
    line [13, 29, 47, 57, 75, 82, 89]
```

2026-12-10 13 → 2026-12-18 89（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `35e6a7fc5acd` · [字段定义](../../DATASET.md)*
