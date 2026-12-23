# XHToken/spark-ace-harness

⭐ 141 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/XHToken/spark-ace-harness) · 个人维护 · 中文 README

**面向 1.7B 本地模型的开源端侧 Agent 运行时框架**

为边缘小模型设计的本地 Agent 运行时：通过行为硬约束（预算强制、流重复守卫）、注意力管理（技能路由、任务状态卡）、声明式结构化技能（确定性脚本处理数学与排版）与磁盘级交付校验四层机制，使 1.7B 本地模型运行办公工作流。支持云上编译工作流为技能包、端侧离线重复执行，并提供同基座的本地文本脱敏模型与 OfficeBench 基准。需 Node.js 24.11+ 与 pnpm，支持 macOS ARM64 与 Windows x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层设计：行为硬约束、注意力管理、声明式技能、磁盘交付校验
- 云编译技能包 + 端侧离线执行，零边际成本重复运行
- 本地 GGUF / OpenAI 兼容端点接入，原生 MCP 与 Agent Skills 支持
- 附 Spark-ACE OfficeBench V1.1 基准与本地文本脱敏工作区

## 适用场景

- 在 16GB 内存笔记本上离线运行办公自动化 Agent
- 把云端验证过的业务工作流固化为本地重复执行的技能包
- 敏感文档在脱敏后再交云端协作
- 对小型模型与 Agent 框架做可复现的办公任务评测

## 场景标签

`Agent 框架` `工作流自动化` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Edge Models Need Edge-Native Agent Harnesses · High-Floor, Low-Burden Runtime for 1.7B Local Models
> L81:  A reusable on-device harness reference—ships with Spark-X2.6-1.7B and works with any local GGUF or OpenAI-compatib
> L142: ## Quick Start

## 星数曲线

```mermaid
xychart-beta
    title "XHToken/spark-ace-harness 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 154
    line [6, 8, 120, 141]
```

2026-12-19 6 → 2026-12-23 141（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7dd8970b6189` · [字段定义](../../DATASET.md)*
