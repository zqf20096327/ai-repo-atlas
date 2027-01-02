# leofuxiaohui/agent-classroom

⭐ 8 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/leofuxiaohui/agent-classroom) · [官网](https://agentclassroom.dev) · 个人维护

**免费实操课程：用纯 Python 构建并验证一个 AI 客服 agent**

面向想动手构建和测试 AI agent 的人群（开发者、PM、售前、独立店主）的免费课程，共 25 个单元，不用任何 agent 框架。学员分四步构建虚构厨房用品店客服 agent Penny：搭建指令/知识/记忆/工具，用困难请求破坏它，再用 evals 与 traces 证明与度量改进。agent 约 2,250 行带注释 Python；课程分浏览器版与本地运行版，本地需安装 uv 并接入任意 OpenAI 兼容模型。许可证分代码 MIT、课程 CC BY-NC-SA 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25 个单元、无 agent 框架，agent 全部代码约 2,250 行可通读
- 12 个工具、BM25 知识检索、代码规则 guardrails 与逐条 trace 记录
- 23 个行为的 evals（支持 pass^k 重复）、LLM judge 与 70 段录制对话练习
- 课程本身可作为只读 MCP 服务器接入 Claude Code / Codex

## 适用场景

- 想从零理解 agent loop、工具调用与 guardrails 的实现原理
- 为客服场景搭建可评测、可观测的 agent 原型
- 学习用 evals 和 traces 验证 agent 行为可靠性
- 把示例 agent 改造接 own 业务规则与知识库

## 场景标签

`教程课程` `聊天机器人` `模型评测` `LLM 可观测性` · 领域:对话与助手

## 证据(README 行号)

> L5: A free, hands-on course: 25 units, no agent framework, and an agent small enough to read in one sitting.
> L30: **Who it's for:** people who want to build and test AI agents (builders, PMs, developers, solution engineers, solo 
> L43: ## The course

## 星数曲线

```mermaid
xychart-beta
    title "leofuxiaohui/agent-classroom 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 7, 8, 8]
```

2026-12-30 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `786d688c5ca6` · [字段定义](../../DATASET.md)*
