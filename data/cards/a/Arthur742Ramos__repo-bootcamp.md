# Arthur742Ramos/repo-bootcamp

⭐ 149 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Arthur742Ramos/repo-bootcamp) · 个人维护

**为开发者把任意仓库生成一套 Day 1 入职文档套件**

基于 GitHub Copilot SDK 的 CLI 工具，输入 GitHub/GitLab/Bitbucket 仓库 URL，由 agent 自主浏览代码库后生成 14+ 份互链 markdown 文档（概览、架构、代码地图、入门任务、依赖、安全等）。机制上使用多轮对话与工具调用（读文件、搜索、元数据）、模型自动回退、Zod schema 校验与失败重试、流式输出；另含交互式问答、缓存、健康/指标评分与 Web UI。需 Node.js ≥24，通过 npm 安装发布版本。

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

- agent 工具调用：Claude 自主读文件、搜索并追踪引用，而非整库塞入上下文
- 生成 14+ 份互链 markdown 文档，含 Mermaid 架构图
- Zod schema 校验 LLM 输出并自动重试
- 22 个 CLI 命令：交互问答、健康/指标/安全评分、耦合图、缓存管理等

## 适用场景

- 新人加入项目时快速生成环境搭建与架构入门材料
- 为大型陌生仓库生成导航与起步任务清单
- 检测仓库文档与代码的漂移并自动修复
- 对外开源项目为贡献者补充 onboarding 文档

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L50: **Repo Bootcamp** uses agentic AI to analyze repositories from GitHub, GitLab, or Bitbucket and generate comprehens
> L86: 1. **Powered by GitHub Copilot SDK** - Leverages the official SDK for agentic AI with tool-calling
> L117: The SDK enables Claude to autonomously explore repositories using custom tools:

## 星数曲线

```mermaid
xychart-beta
    title "Arthur742Ramos/repo-bootcamp 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 129 --> 150
    line [132, 130, 135, 136, 137, 138, 139, 140, 141, 144, 145, 147, 148, 149]
```

2026-11-02 132 → 2026-12-05 149（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3cde03b9934e` · [字段定义](../../DATASET.md)*
