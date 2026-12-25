# sarkar-dipankar/fragaria

⭐ 20 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/sarkar-dipankar/fragaria) · [官网](https://pypi.org/project/fragaria/) · 组织维护

**开发者可用的 CoT 推理 API 库：多 LLM 提供商+RL 路径选择**

以 Python 库、CLI 与 HTTP 服务三种形态提供的链式思维推理引擎：将输入问题分类，生成多条 CoT 推理路径并行执行，综合结果后按评分更新 SQLite 数据库与 RL 策略，影响后续路径选择。LLM 调用可在 OpenAI、Groq、Together.ai 之间切换，需在 config.yaml 中配置 API key 方可运行。API 服务暴露 /v1/chat/completions 端点，附带 Swagger UI/ReDoc 文档与 CORS 支持。MIT 许可，由 TerraPrompt 团队维护。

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

- 多路径 CoT 并行推理：生成、执行、综合、评估打分
- 基于 SQLite 评分与 UCB 算法的 RL 策略更新，随使用改进路径选择
- 同一引擎提供 Python 库、CLI（fragaria）与 API 服务（fragaria-server）
- 支持 OpenAI/Groq/Together.ai 提供商切换与 YAML 配置

## 适用场景

- 在自己的 Python 项目中接入链式思维推理回答复杂问题
- 部署一个 OpenAI 兼容端点的 CoT 推理 API 服务
- 用命令行快速分析逻辑谜题类问题

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: - **Multi-Provider Support**: Seamlessly switch between OpenAI, Groq, and Together.ai as LLM providers.
> L177: - `parallel_cot_reasoning(text, system_prompt)`: Main entry point that performs the complete CoT reasoning process
> L184: - `select_cot_paths(problem_type, n)`: Selects reasoning paths using UCB algorithm

## 星数曲线

```mermaid
xychart-beta
    title "sarkar-dipankar/fragaria 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-23 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `944603d51706` · [字段定义](../../DATASET.md)*
