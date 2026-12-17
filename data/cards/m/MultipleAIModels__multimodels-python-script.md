# MultipleAIModels/multimodels-python-script

⭐ 82 · MIT · 推送 2026-12-14 · [GitHub](https://github.com/MultipleAIModels/multimodels-python-script) · [官网](https://www.ablitmodels.com) · 组织维护

**统一 AI API 平台 ablitmodels 的 Python 示例代码库**

ablitmodels 平台的 Python 示例集合：通过 OpenAI 兼容接口以一个 API key 调用 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型，支持 OpenAI 与 Anthropic 两种 API 格式。仓库提供 6 个示例脚本，覆盖聊天补全、流式输出、模型列表、多轮对话、工具调用与 Anthropic Messages API，并附定价表与 VS Code 插件（Cline/Continue/Roo Code）接入说明。需 Python 3.8+ 与 ablitmodels API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容接口，改 base URL 与 key 即可复用 openai 包
- 6 个示例脚本：流式输出、工具调用、多轮对话、Anthropic Messages 等
- 提供 abliterated（移除拒绝行为）模型与定价表
- 支持 async 客户端与 VS Code 编码插件接入

## 适用场景

- 用一个 key 在 Python 项目中调用多家模型
- 在 FastAPI/Django/Jupyter 中接入 LLM API
- 为 Cline/Continue/Roo Code 配置自定义模型端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: ablitmodels is OpenAI-compatible, so you reuse the `openai` package and change
> L149: AblitModels is a unified AI API platform that gives developers access to multiple AI models through one API.

## 星数曲线

```mermaid
xychart-beta
    title "MultipleAIModels/multimodels-python-script 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 7 --> 88
    line [13, 29, 47, 57, 75, 82]
```

2026-12-10 13 → 2026-12-17 82（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ec69aebbf9a4` · [字段定义](../../DATASET.md)*
