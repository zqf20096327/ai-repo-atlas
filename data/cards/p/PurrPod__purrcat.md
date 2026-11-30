# PurrPod/purrcat

⭐ 100 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/PurrPod/purrcat) · [官网](https://purrpod.github.io/) · 组织维护 · 中文 README

**开发者自定义与扩展 Agent 的开源基础框架**

PurrCat 是以信息论为设计思路的 Agent 基础框架：通过 UI 插件构建信息输入通道、以 yaml 编排 DAG 工作流与 Agent Loop、分层注入短期记忆与 PurrMemo 的情景/语义记忆及知识图谱；SubAgent 共享上下文并独立运行。插件系统兼容 MCP 服务器与 Agent Skills 格式技能，内置市场安装，进化工厂支持自动生成技能并经评估器校验。执行环境运行于 Docker 沙箱，通过目录允许/拒绝列表限制宿主文件访问。目前仅提供源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- yaml 编排 DAG 工作流与 Agent Loop
- 兼容 MCP 服务器与 Agent Skills 格式技能的插件生态
- Trace2Skill 自动生成技能并经评估器校验，支持热重载与回滚
- Docker 沙箱隔离执行环境与宿主文件访问控制

## 适用场景

- 搭建可自定义工作流与记忆机制的 Agent
- 为 Agent 开发并评估技能、MCP 工具与 UI 插件
- 在隔离沙箱中让 Agent 自主执行命令与文件操作

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Build an Agent That Works Your Way**
> L65: - **Extensibility from tools to execution paradigms**: Tools, skills, sensors, Agent Loops, workflows, and UI panel
> L67: - **Open plugin ecosystem**: Compatible with MCP servers and Agent Skills-format skills, installable through the bu

## 星数曲线

```mermaid
xychart-beta
    title "PurrPod/purrcat 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-30"]
    y-axis "stars" 55 --> 104
    line [79, 83, 85, 88, 90, 91, 59, 96, 98, 99, 100, 100]
```

2026-10-28 79 → 2026-11-30 100（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `b5548585d7ca` · [字段定义](../../DATASET.md)*
