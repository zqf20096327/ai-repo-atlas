# rchrp/Blame

⭐ 17 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/rchrp/Blame) · [官网](https://blame.so) · 组织维护

**给开发者并行运行编码 agent 的桌面应用：每个任务一份独立运行副本**

开源桌面应用，将编码任务分发给多个并行运行的 agent，并为每个任务提供隔离的运行副本：独立分支/worktree、独立容器与端口、可选的全新数据库（按项目自身的安装/迁移/种子步骤生成）。任务评审时可在内置浏览器中试运行变更页面，agent 回复可附截图，随后本地合并或拒绝。底层用 Rust 编写的引擎（Light Semantic Harness）提供 5 个受约束工具限制 agent 的读写与命令执行。macOS/Windows 经自带 VM 运行容器，Linux 原生运行并依赖 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务独立的 worktree、容器、端口与全新数据库
- 任务评审时内置浏览器实时预览，支持 Approve & Merge / Request Changes / Reject
- Rust 引擎提供 search_code/read_code/edit_code/run_task/finish_task 五个受检工具
- 支持接入 Claude 计划、ChatGPT 计划、API key 或本地模型等 OpenAI 兼容端点

## 适用场景

- 并行派发多个编码任务而不互相冲突
- 合并前实际运行并点验 agent 的改动
- 为每个任务自动生成迁移并种子化的隔离数据库

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Blame is a free, open-source desktop app that runs coding agents in parallel.
> L93: Blame runs the agents for you, on the AI provider you connect: your Claude plan through Claude Code, your ChatGPT p
> L99: 1. **Blame reads your project once.** A setup agent reads the code and writes a preview manifest in `.blame/initial

## 星数曲线

```mermaid
xychart-beta
    title "rchrp/Blame 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-28", "2026-12-30"]
    y-axis "stars" 10 --> 18
    line [11, 13, 14, 15, 17, 17]
```

2026-12-03 11 → 2026-12-30 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `812c27f15c73` · [字段定义](../../DATASET.md)*
