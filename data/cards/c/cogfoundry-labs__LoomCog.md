# cogfoundry-labs/LoomCog

⭐ 18 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/cogfoundry-labs/LoomCog) · 组织维护

**把提示词与 agent 工作流编译打包为可运行 AI 软件的平台**

LoomCog 提供 AI work 的编译器与运行时：将提示词、技能与多步骤 agent 工作流编译为可复用的 AI work IR（中间表示），再打包为可部署的 SkillApp，支持版本管理、发布与分发。运行时具备依赖感知的并行执行、模型与工具路由、缓存复用、校验与重试等能力。包含 CLI 开发者工具包、SkillCompiler 参考编译器与执行平台三部分，当前处于 Beta 阶段，部分功能仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将 AI work 编译为 IR 并打包为可部署的 SkillApp
- 依赖感知的安全并行执行与中间结果复用
- CLI 可与 Claude Code、Codex、Cline、OpenClaw 等工具配合，兼容 MCP 环境
- 开放 IR 规范，允许社区构建兼容的替代编译器与执行平台

## 适用场景

- 把多步骤 agent 工作流打包为可版本管理的软件单元
- 批量任务中自动发现可并行步骤并安全执行
- 通过 API、MCP 或 CLI 调用已发布的 SkillApp

## 场景标签

`提示工程` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L72: LoomCog provides a compiler and runtime layer for this new software primitive:
> L111: - an open-source developer toolkit (CLI)
> L180: The LoomCog execution platform is CogFoundry's reference implementation of a managed runtime for compiled AI syste

## 星数曲线

```mermaid
xychart-beta
    title "cogfoundry-labs/LoomCog 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-16 18 → 2026-12-18 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ba75da992f1a` · [字段定义](../../DATASET.md)*
