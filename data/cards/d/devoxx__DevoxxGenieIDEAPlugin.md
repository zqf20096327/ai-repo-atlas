# devoxx/DevoxxGenieIDEAPlugin

⭐ 697 · Java · MIT · 推送 2026-12-03 · [GitHub](https://github.com/devoxx/DevoxxGenieIDEAPlugin) · [官网](https://genie.devoxx.com) · 组织维护

**IntelliJ IDEA 的 LLM 代码助手插件，支持本地与云端模型**

面向 IntelliJ IDEA 用户的 Java 实现 LLM 代码助手插件，提供代码评审、测试、解释与 Agent 模式的自主代码修改。接入 Ollama、LMStudio、GPT4All、Llama.cpp、Exo 等本地运行时及多家云端 API。关键机制包括：基于 Backlog.md 的规格驱动开发与 Kanban 任务浏览、带依赖排序的 Agent Loop 批量执行、Gitleaks/OpenGrep/Trivy 扫描器作为 LLM 工具调用、SKILL.md 技能文件加载、FIM 代码补全、Agent Traces 离线记录。安装方式为 JetBrains Marketplace 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持本地 LLM（Ollama、LMStudio、GPT4All、Llama.cpp、Nativ、Exo、Rapid-MLX）与多家云端提供商
- 规格驱动开发：Backlog.md 任务 + Spec Browser + Agent Loop 批量执行
- 安全扫描器（Gitleaks/OpenGrep/Trivy）作为 LLM agent 工具并自动生成任务
- SKILL.md 技能文件与 ACP/CLI Runners 接入外部 agent（Claude Code、Gemini CLI、Copilot）

## 适用场景

- 在 IDE 中用本地模型做代码评审与解释
- 用 Agent 模式自主修改代码并按任务清单批量实现
- 让 LLM 运行安全扫描并把发现转为待办任务
- 在 Apple Silicon 设备集群上运行本地推理

## 场景标签

`代码审查` `编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L8: Devoxx Genie is a fully Java-based LLM Code Assistant plugin for IntelliJ IDEA, designed to integrate with local LLM
> L18: **🆕 Spec Driven Development (SDD)** — Define tasks in `Backlog.md`, browse them in the Spec Browser with Task List 
> L135: - **🤖 Agent Mode** *(v0.9.4+)*: Autonomous code exploration and modification with built-in tools (read, write, edi

## 星数曲线

```mermaid
xychart-beta
    title "devoxx/DevoxxGenieIDEAPlugin 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-19", "2026-12-02", "2026-12-04"]
    y-axis "stars" 685 --> 698
    line [687, 688, 686, 689, 690, 691, 693, 696, 697, 697]
```

2026-11-01 687 → 2026-12-04 697（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `caf00117d089` · [字段定义](../../DATASET.md)*
