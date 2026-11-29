# Arthur742Ramos/repo-bootcamp

⭐ 145 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Arthur742Ramos/repo-bootcamp) · 个人维护

**为开发者把任意仓库自动生成 14+ 份入职文档**

基于 GitHub Copilot SDK 的 CLI 工具，分析 GitHub/GitLab/Bitbucket 仓库并生成 14+ 份互联的 Markdown 入职文档（概览、架构图、代码地图、入门任务、依赖分析、安全发现等）。Agent 通过工具调用自主读取与检索文件，支持多语言仓库、交互式问答、文档漂移检测、健康/指标评分、缓存管理与 Web UI。要求 Node.js >= 24，通过 npm 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成 14+ 份互联 Markdown 入职文档（BOOTCAMP/ARCHITECTURE/FIRST_TASKS 等）
- 基于 Copilot SDK 的 agentic 工具调用：选择性读取文件而非整库入上下文
- 22 个 CLI 命令：问答、健康/指标评分、耦合图、循环依赖检测、任务发现
- Zod schema 校验 LLM 输出并自动重试，模型自动回退选择

## 适用场景

- 新成员加入项目时快速获得架构与上手指南
- 为开源仓库生成贡献者入门材料
- 检测文档与代码的漂移并自动修复
- 回答关于代码库的自然语言问题

## 场景标签

 · 领域:开发者工具/文档生成

## 证据(README 行号)

> L50: **Repo Bootcamp** uses agentic AI to analyze repositories from GitHub, GitLab, or Bitbucket and generate comprehens
> L160: - **Complete Documentation Suite** - Generates 14+ interconnected markdown files
> L86: 1. **Powered by GitHub Copilot SDK** - Leverages the official SDK for agentic AI with tool-calling

## 星数曲线

```mermaid
xychart-beta
    title "Arthur742Ramos/repo-bootcamp 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-29"]
    y-axis "stars" 129 --> 146
    line [130, 131, 132, 130, 135, 136, 137, 138, 139, 140, 141, 144, 145]
```

2026-10-27 130 → 2026-11-29 145（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `52d975250c6d` · [字段定义](../../DATASET.md)*
