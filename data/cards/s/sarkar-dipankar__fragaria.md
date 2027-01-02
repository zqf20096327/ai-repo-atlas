# sarkar-dipankar/fragaria

⭐ 20 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sarkar-dipankar/fragaria) · [官网](https://pypi.org/project/fragaria/) · 组织维护

**Python CoT 推理 API/库：多 LLM 提供商+RL 优化答题**

Fragaria 提供 Chain of Thought 推理能力，支持作为 Python 库、CLI 命令与 Web API 服务三种使用方式。工作流程包括问题分类、多推理路径生成、并行执行、结果组合与评分，并用 SQLite 存储路径得分，以 RL（UCB 选择）影响后续路径选择。需在 YAML 配置中填写所用提供商的 API key 方可运行；API 兼容 /v1/chat/completions 格式，提供 Swagger UI/ReDoc 文档与 CORS 支持。由 TerraPrompt 团队维护，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商切换：OpenAI、Groq、Together.ai
- 多 CoT 路径并行执行并组合结果，SQLite 得分库驱动 RL 更新
- 提供 Python 库、CLI（fragaria）与 API 服务器（fragaria-server）三种入口
- OpenAPI 文档（Swagger UI/ReDoc）与 CORS 内置支持

## 适用场景

- 以 API 形式给应用接入 CoT 推理答题能力
- 在 Python 项目里调用 analyze_problem 解复杂推理题
- 用 CLI 快速测试各类推理问题

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: Fragaria is a powerful and flexible Chain of Thought (CoT) reasoning library that leverages various Language Model (
> L110: You can now send POST requests to `http://localhost:8000/v1/chat/completions` to use the Chain of Thought reasonin
> L155: 1. **Problem Classification**: Categorizes the input problem into known or new problem types.

## 星数曲线

```mermaid
xychart-beta
    title "sarkar-dipankar/fragaria 星数(近 2 点)"
    x-axis ["2026-12-23", "2027-01-02"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-23 20 → 2027-01-02 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `565de815d984` · [字段定义](../../DATASET.md)*
