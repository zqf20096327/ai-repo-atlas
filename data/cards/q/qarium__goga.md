# qarium/goga

⭐ 46 · Python · BSD-3-Clause · 推送 2026-12-20 · [GitHub](https://github.com/qarium/goga) · 个人维护

**AI-SDLC 平台：把智能体开发流程编排为可复用流水线**

以流水线、工具、SDD（规格驱动开发）三支柱组织的智能体工程框架：开发流程以扁平 YAML 声明为流水线，能力打包为 goga-tool-* 插件进入共享目录，任意已安装的 CLI 智能体可在任意阶段被调用。内置 6 条流水线（development/refinement/bugfix/patch/review/sync），支持 communication 检查点切换人工/自主执行、workflow 文件按阶段配置智能体与环境变量。流水线在 Docker 容器内运行，支持中断恢复；提供 pipx 安装。面向用智能体做软件开发的工程团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流水线以扁平 YAML 声明，不绑定具体智能体，Claude/Codex/Qwen/OpenCode 等可按阶段调用
- 内置 6 条 SDD 流水线与 specify→accept 完整规格驱动开发周期
- workflow 文件提供 16 个运行时配置杠杆（按阶段换智能体、循环、自动批准、手动暂停等）
- goga build/pipeline 在 Docker 容器内运行，状态持久化并支持断点恢复

## 适用场景

- 把团队的开发方法论固化为可跨项目复用的流水线
- 在规格、实现、评审各阶段指定不同智能体协作
- 以人在环或全自动模式跑通从规格到验收的交付周期
- 用 goga drift 校验 CODEMANIFEST 声明与代码的一致性

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: Goga turns engineering processes into reusable software. Define them as pipelines, package capabilities as tools, us
> L24: AI development without a framework collapses into uncoordinated agent runs — the cycle cannot be reproduced, there 
> L125: A **pipeline** is a declarative scenario of stages an agent walks through to deliver a piece of work — specify, re

## 星数曲线

```mermaid
xychart-beta
    title "qarium/goga 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 44 --> 47
    line [45, 46, 46]
```

2026-11-23 45 → 2026-12-22 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `ba8dbe1b190b` · [字段定义](../../DATASET.md)*
