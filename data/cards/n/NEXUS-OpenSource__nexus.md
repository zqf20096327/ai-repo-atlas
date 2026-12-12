# NEXUS-OpenSource/nexus

⭐ 5 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/NEXUS-OpenSource/nexus) · [官网](https://nexus-opensource.github.io/nexus/) · 组织维护

**本地优先的桌面代码库理解工作台，AI 改动须经审批**

基于 Tauri 2（Rust 核心 + React 19 界面）的开源桌面应用，覆盖 macOS/Windows/Linux。无需 AI 与 API key 即可对本地项目建立索引：模块与依赖图、循环依赖、热点文件、符号引用、全项目搜索，并生成不含源码的可分享 HTML 报告与 Mermaid 图。AI 部分：agent 在隔离 Git worktree 中研究、规划、编写并自审，计划、每条命令与最终 diff 均需用户批准，命令可沙箱执行；支持接入本地或远程模型并在 Model Lab 中对比评测。明确声明自身不是编辑器，需搭配 VS Code 等 IDE 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无 AI 无 API key 的代码库架构索引：模块、导入、循环依赖、热点文件
- agent 改动写入隔离 worktree，计划/命令/diff 三层审批门槛
- 支持 Ollama、llama.cpp、LM Studio、Anthropic、OpenAI 等模型接入与本地基准对比
- 可分享 HTML 代码库报告，不含源码，地图可复制为 Mermaid

## 适用场景

- 快速了解陌生项目的模块结构与依赖关系
- 让 AI agent 在隔离环境中提改动，逐步审批后再落盘
- 生成不含源码的架构报告分享给团队或用于 README
- 在本地对比不同模型在自己代码任务上的表现

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: An open-source desktop workspace for macOS, Windows and Linux. It maps any local project without AI,
> L26: - **See the shape of a codebase in seconds, with no AI and no API key.** Modules and the imports between them, depe
> L28: - **Agents that ask first.** An agent researches, plans, writes in a separate Git worktree, runs tests and reviews 

## 星数曲线

```mermaid
xychart-beta
    title "NEXUS-OpenSource/nexus 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-12"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-11-29 5 → 2026-12-12 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c9b6fde9e40a` · [字段定义](../../DATASET.md)*
