# jieyefriic/rp-engine

⭐ 1,203 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/jieyefriic/rp-engine) · [官网](https://crates.io/crates/riceprompt-engine) · 个人维护 · 中文 README

**Rust 编写的 YAML agent 工作流执行引擎**

用户用单个 YAML 声明式文件描述 agent 工作流（节点、边、提示词、数据源、MCP 工具），引擎解析、解析依赖并按图执行：发起 LLM 调用、运行 Rhai 脚本、查询数据库、调用 MCP 工具、迭代数据、编排多 agent 计划。面向希望在代码中运行 agent 工作流的 Rust 开发者。附带 rp-eval CLI，在标注数据集上对比基线与候选工作流版本，支持 CI 门槛判定；提供 checkpoint/resume 支持长任务暂停恢复。API 处于 0.1.x，版本间可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单个 YAML 文件声明完整工作流（图、提示词、数据源、provider）
- 多 provider LLM 支持：OpenAI、Anthropic、Gemini、DeepSeek 等 11 家及 OpenAI 兼容端点
- 节点类型含 supervisor 多 agent 路由、subgraph、iterator、Rhai 脚本、MCP 工具
- rp-eval CLI 在标注数据集上做基线/候选工作流对比评估，支持 CI 集成

## 适用场景

- 用 YAML 定义并执行多 agent 工作流
- 在 CI 中对比新旧工作流版本后决定是否升级
- 对接数据库与 REST API 构建数据驱动的 LLM 流水线

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: YAML-native agent workflow execution engine, written in Rust.
> L7: executes the graph: making LLM calls, running scripts, querying databases,
> L8: calling MCP tools, iterating over data, and orchestrating multi-agent plans.

## 星数曲线

```mermaid
xychart-beta
    title "jieyefriic/rp-engine 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2026-12-24", "2026-12-25", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1201 --> 1208
    line [1206, 1207, 1205, 1202, 1203, 1204, 1203, 1203]
```

2026-12-04 1,206 → 2027-01-02 1,203（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bbd228933232` · [字段定义](../../DATASET.md)*
