# mlflow/skills

⭐ 101 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/mlflow/skills) · 组织维护

**给编码 Agent 装上 MLflow LLMOps 技能包，构建调试评测 GenAI 应用**

面向编码 Agent 的 MLflow 技能集合：包含路由分发、入门配置、文档检索、SageMaker 接入、链路埋点/检索/分析/指标、评测设计与 Agent 改进共 10 个技能，让支持 Skills 的编码助手掌握 MLflow 的追踪、评测与可观测性用法。通过 npx 安装器、git clone 或项目级 submodule 安装；可选 UserPromptSubmit 钩子按提示词自动推荐技能。要求 MLflow 3.8+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个技能覆盖 MLflow 追踪、评测、可观测性与 Agent 改进
- npx skills add 一键安装，支持项目级 submodule 共享
- 可选 UserPromptSubmit 钩子自动检测并推荐技能
- 附带 YAML 场景测试套件验证技能实际行为

## 适用场景

- 让编码 Agent 自动为 LangChain/OpenAI 应用添加 MLflow 埋点
- 分析失败 trace 定位根因并给出修复建议
- 为 Agent 搭建评测数据集与打分器并跑评测
- 查询 token 用量趋势等聚合指标

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: > Turn your favorite coding agent into an LLMOps expert with MLflow skills.
> L7: Build, debug, and evaluate GenAI applications with confidence. These skills give your AI coding assistant deep knowl
> L9: Works with any coding agent that support Skills, including Claude Code, Cursor, Codex CLI, Gemini CLI, and OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "mlflow/skills 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 91 --> 102
    line [92, 93, 94, 95, 96, 97, 98, 101, 101]
```

2026-12-02 92 → 2027-01-01 101（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2b4755d9074e` · [字段定义](../../DATASET.md)*
