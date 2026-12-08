# google/agents-cli

⭐ 6,534 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/google/agents-cli) · [官网](https://google.github.io/agents-cli/) · 组织维护

**让编码助手成为在 Google Cloud 上构建、评估、部署 AI Agent 的专家的 CLI**

面向使用编码助手的开发者提供 CLI 命令与 Agent 技能集：覆盖 ADK（Python/Go 等）项目脚手架、代码规范、评估方法（指标、数据集、LLM-as-judge）、部署到 Google Cloud（Agent Runtime/Cloud Run/GKE）、Gemini 注册与可观测性。可被 Claude Code、Codex、Antigravity 等编码代理加载技能调用，也可独立在终端运行全部命令。前置要求 Python 3.11+、uv 与 Node.js；云部署需 Google Cloud 项目，本地开发可用 AI Studio API key。默认发送遥测，可用环境变量关闭。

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

- 以技能包形式让编码代理掌握 ADK 开发、评估、部署生命周期
- CLI 可脱离编码代理独立运行 scaffold/eval/deploy 等命令
- 评估工具链含数据集合成、对比、失败模式聚类与 prompt 自动调优
- 支持通过扩展机制添加第三方技能套件

## 适用场景

- 在 Google Cloud 上从零创建并部署 ADK agent 项目
- 为已有 agent 项目补充评估与 CI/CD 流程
- 用 eval 命令对 agent 推理结果进行评分与失败分析

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The CLI and skills for building agents on Gemini platform.
> L16: **Agents CLI in Gemini platform** (`agents-cli`) gives your coding agent the skills and commands to build, scale, g
> L118: No. **`agents-cli` is a tool *for* coding agents, not a coding agent itself.** It provides the CLI commands and sk

## 星数曲线

```mermaid
xychart-beta
    title "google/agents-cli 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6128 --> 6561
    line [6164, 6319, 6339, 6344, 6346, 6349, 6355, 6362, 6364, 6371, 6373, 6380, 6382, 6392, 6397, 6402, 6417, 6428, 6441, 6461, 6467, 6474, 6487, 6492, 6517, 6525, 6525]
```

2026-11-07 6,164 → 2026-12-08 6,525（+361）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1fc189cfec68` · [字段定义](../../DATASET.md)*
