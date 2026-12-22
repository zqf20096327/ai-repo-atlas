# doganarif/promptpilot

⭐ 77 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/doganarif/promptpilot) · 个人维护

**给开发者做提示词版本管理与 A/B 测试的 CLI 工具**

PromptPilot 提供 AI 提示词的版本管理、A/B 测试与性能度量，以 Python 库和 CLI 两种形式发布。提示词以 YAML 文件存储，支持脱离 Git 的版本保存与历史追踪；A/B 测试按 token 用量与输出质量对比不同提示词版本，支持批量测试多个输入。通过 .env 文件配置各服务商 API key，依赖懒加载缩短启动时间，并提供可扩展的 provider/formatter 架构与 Python API。需要 Python 3.11+ 和所用服务的 API key。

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

- 提示词版本管理（YAML 存储，可脱离 Git）
- 基于 token 用量与输出质量的 A/B 测试与批量测试
- 多 provider 支持与可扩展 provider/formatter 架构
- 同时提供 CLI 与 Python API

## 适用场景

- 追踪生产环境中提示词的迭代历史
- 对比两个提示词版本的 token 开销与回答质量
- 在自有工作流中通过 Python API 批量测试提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: A fast, lightweight Python library and CLI tool for versioning, testing, and optimizing your AI prompts across multi
> L22: - **Version control** for your AI prompts, with or without Git
> L24: - **Multi-provider support** for OpenAI, Claude, Llama, and HuggingFace

## 星数曲线

```mermaid
xychart-beta
    title "doganarif/promptpilot 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-22"]
    y-axis "stars" 76 --> 79
    line [78, 77, 77]
```

2026-11-23 78 → 2026-12-22 77（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `78902a5c81d5` · [字段定义](../../DATASET.md)*
