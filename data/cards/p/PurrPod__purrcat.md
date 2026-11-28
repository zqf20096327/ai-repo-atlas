# PurrPod/purrcat

⭐ 100 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/PurrPod/purrcat) · [官网](https://purrpod.github.io/) · 组织维护 · 中文 README

**面向开发者的可编排插件化 Agent 基础框架**

以信息论为核心设计理念的 Agent 基础框架，提供 Electron 桌面应用与 8000 端口的 API 服务。核心机制包括：UI 插件作为沟通通道、yaml 编排的 DAG 工作流、多层混合记忆（工作记忆/MEMORY.md/情景与语义记忆/知识图谱）、共享上下文的 SubAgents、以及插件生态（兼容 MCP 服务器与 Agent Skills 格式，内置市场安装）。另有 RSI 自进化系统（Trace2Skill、生成后内置评估、热重载）与 Docker 沙箱隔离执行。目前仅支持源码安装，无预打包桌面安装包。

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

- yaml 配置的 DAG 工作流与 Agent Loop 编排
- 兼容 MCP 服务器与 Agent Skills 格式的插件生态
- Trace2Skill 自进化：自动生成技能并经内置评估器校验
- Docker 沙箱隔离执行与主机文件访问白/黑名单

## 适用场景

- 按个人工作流编排 Agent Loop 与信息注入方式
- 搭建可热插拔 UI 插件与技能扩展的 Agent 平台
- 在沙箱环境中长期运行带记忆与目标的 Agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: An Agent foundation designed around information theory
> L99: PurrCat aims to be a customizable, extensible, and sustainably evolving Agent foundation.
> L67: - **Open plugin ecosystem**: Compatible with MCP servers and Agent Skills-format skills, installable through the bu

## 星数曲线

```mermaid
xychart-beta
    title "PurrPod/purrcat 星数(近 14 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-28"]
    y-axis "stars" 55 --> 104
    line [64, 77, 79, 83, 85, 88, 90, 91, 59, 96, 98, 99, 100, 100]
```

2026-10-26 64 → 2026-11-28 100（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7ded6f510318` · [字段定义](../../DATASET.md)*
