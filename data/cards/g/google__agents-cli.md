# google/agents-cli

⭐ 6,638 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/google/agents-cli) · [官网](https://google.github.io/agents-cli/) · 组织维护

**给编码助手加装技能与命令，在 Google Cloud 上构建、评估、部署 agent**

agents-cli 提供 CLI 命令与 Agent Skills 两类能力：技能文件让编码助手掌握 ADK（Python/Go 等）开发规范、项目脚手架、评估方法（指标、数据集、LLM-as-judge）、部署（Agent Runtime、Cloud Run、GKE）与可观测性知识；CLI 本身也可独立使用，覆盖 create、run、eval、deploy、publish 等全生命周期命令。目标用户是使用编码 agent 的开发者。需 Python 3.11+、uv、Node.js；本地开发可用 AI Studio key，部署需 Google Cloud。默认向用户自己的 GCP 项目写入使用遥测，可用环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 为编码助手（Antigravity CLI/Claude Code/Codex 等）注入 agent 开发技能
- CLI 可脱离编码助手独立运行 scaffold、eval、deploy 等命令
- 评估子命令覆盖生成、评分、对比、失败聚类与 prompt 自动调优
- 2.0 alpha 提供 Agent Command Center 可视化工作台

## 适用场景

- 用熟悉的编码助手快速搭建 ADK agent 项目
- 对 agent 做数据集评估、指标打分与失败模式分析
- 把 agent 部署到 Google Cloud 并接入 CI/CD 与日志追踪

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Agents CLI in Gemini platform** (`agents-cli`) gives your coding agent the skills and commands to build, scale, g
> L123: No. **`agents-cli` is a tool *for* coding agents, not a coding agent itself.** It provides the CLI commands and sk
> L135: Yes. The CLI works standalone — you can run `agents-cli scaffold`, `eval`, `deploy`, and every other command direc

## 星数曲线

```mermaid
xychart-beta
    title "google/agents-cli 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6379 --> 6662
    line [6402, 6417, 6428, 6441, 6461, 6467, 6474, 6487, 6492, 6517, 6525, 6534, 6544, 6554, 6559, 6576, 6579, 6583, 6589, 6599, 6600, 6612, 6619, 6625, 6632, 6639, 6638]
```

2026-11-26 6,402 → 2026-12-25 6,638（+236）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ae73a256f5b1` · [字段定义](../../DATASET.md)*
