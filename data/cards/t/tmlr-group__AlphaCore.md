# tmlr-group/AlphaCore

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/tmlr-group/AlphaCore) · [官网](https://alphaapollo.org/) · 组织维护 · 中文 README

**给 Alpha 系 agent 应用提供共享执行运行时与工具沙箱**

AlphaCore 是 Alpha 生态四个 Python 包中的基础层，为 AlphaApollo、AlphaDiana、AlphaHebe 提供共享执行基础：统一模型适配（OpenAI 兼容端点、Codex、verl、Hugging Face 批量推理）、Bash 与文件工具的本地/Docker/rootless Podman 沙箱执行、run 内作用域记忆与可选跨 run 持久记忆、内容寻址存储与 SQLite 快照。分发为多个可选 extras 的包，并附 CLI（alphacore-cli）、浏览器/终端 Workbench 与 HTTP 推理网关（alphacore-serving）等独立接口包。安装基于 Conda + Python 3.10+，从源码 checkout 安装。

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

- 统一 OpenAI 兼容端点、Codex、verl 与 Hugging Face 批量推理的模型适配 API
- Bash/文件工具在本地、Docker、rootless Podman 沙箱执行，带输出上限与进程清理
- run 内作用域记忆加可选跨 run 持久记忆
- CLI、GUI/TUI Workbench 与带准入/排空的 HTTP 推理网关按需安装

## 适用场景

- 为多个 agent 应用复用同一套模型适配与工具沙箱执行层
- 通过 HTTP 网关为多个 agent 共享模型推理服务
- 在 shell 中运行工作流、评分基准与优化 harness

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Shared execution runtime, sandboxed tools, storage, and interfaces for the Alpha ecosystem.
> L17: AlphaHebe. It unifies model adapters,
> L40: |**AlphaCore** (this repository)|Model adapters, sandboxed tool execution, memory, storage, environment contracts, 

## 星数曲线

```mermaid
xychart-beta
    title "tmlr-group/AlphaCore 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-25"]
    y-axis "stars" 3 --> 31
    line [5, 24, 27, 29, 29]
```

2026-12-07 5 → 2026-12-25 29（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d7f22557057c` · [字段定义](../../DATASET.md)*
