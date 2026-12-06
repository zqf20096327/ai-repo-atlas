# Arthur742Ramos/repo-bootcamp

⭐ 149 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Arthur742Ramos/repo-bootcamp) · 个人维护

**把 GitHub 仓库转成新人入职文档套件的 CLI 工具**

基于 GitHub Copilot SDK 的 TypeScript CLI，读取 GitHub/GitLab/Bitbucket 仓库，由 Claude 自主探索代码库并生成 14+ 份关联 Markdown 文档（BOOTCAMP、ONBOARDING、ARCHITECTURE、FIRST_TASKS 等）。输出经 Zod schema 校验并自动重试；另提供 22 个命令：交互问答、健康/指标/安全评分、耦合图、循环依赖检测、任务发现、Web UI 等。要求 Node.js ≥24，模型按 claude-opus-4-5 → claude-sonnet-4-5 自动回退；README 自述生成耗时未做新鲜基准验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Copilot SDK 工具调用让 Claude 自主读文件、搜索、跟随引用
- 生成 14+ 份相互关联的 Markdown 入职文档
- 22 命令 CLI：交互问答、健康评分、循环依赖检测、任务发现等
- 支持 GitHub/GitLab/Bitbucket 与 TypeScript/Python/Go/Rust/Java 等语言

## 适用场景

- 新人加入项目时快速生成环境搭建与架构入门文档
- 检测已有文档与代码库的漂移并自动修复
- 分析模块耦合、循环依赖与变更影响
- 从仓库 starter 任务自动生成 GitHub issues

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L50: **Repo Bootcamp** uses agentic AI to analyze repositories from GitHub, GitLab, or Bitbucket and generate comprehens
> L86: 1. **Powered by GitHub Copilot SDK** - Leverages the official SDK for agentic AI with tool-calling
> L156: - **GitHub Copilot SDK Integration** - Built on the official SDK for agentic AI capabilities

## 星数曲线

```mermaid
xychart-beta
    title "Arthur742Ramos/repo-bootcamp 星数(近 14 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 129 --> 150
    line [130, 135, 136, 137, 138, 139, 140, 141, 144, 145, 147, 148, 149, 149]
```

2026-11-06 130 → 2026-12-06 149（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d90d0ab5aae2` · [字段定义](../../DATASET.md)*
