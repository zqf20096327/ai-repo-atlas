# MasihMoafi/Elpis

⭐ 55 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/MasihMoafi/Elpis) · [官网](https://elpis.masihmoafi.com/) · 个人维护

**Linux 上的开源编码 agent 工作区：按文件控制上下文与权限**

基于 OpenAI Codex 的开源 fork，提供共享同一 Rust 引擎的桌面（Electron）与终端两个应用。核心机制：按文件选择 agent 可见的上下文（Context Ledger 含 token 估算）、为每个 agent 分配独立 Git worktree 并检查越界写入、任务板上编排带检查器的多 agent 工作流、从变更回溯到产生它的对话。支持语音输入、插件技能导入与从 Codex/Claude Code/fx 导入历史。当前为 alpha，仅支持 Linux x86_64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按文件控制 agent 上下文可见性与写权限，Context Ledger 显示 token 估算
- 每个 writer agent 使用独立 Git worktree，越界写入的步骤会被判失败
- 对话可分支为数百个 agent，Map 视图展示分支结构并支持跳转
- Smart Prune 在工具输出进入历史前做压缩，并保留原始文本审计记录

## 适用场景

- 在 Linux 上以图形界面或终端运行多 agent 编码工作流
- 限制每个编码 agent 能看到和能改动的文件范围
- 从某次代码变更回溯定位产生它的对话与检查记录

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Elpis is an open-source fork of OpenAI Codex for Linux. Its desktop and terminal apps share one Rust engine and a l
> L90: In a Git project, Elpis gives each writer a separate worktree. Two writers scheduled in parallel must have disjoint
> L107: Use GPT, Claude, Gemini or OpenRouter with a supported account or key. Elpis keeps the conversation, context choic

## 星数曲线

```mermaid
xychart-beta
    title "MasihMoafi/Elpis 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-23", "2026-12-26"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-27 54 → 2026-12-26 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c27ab97c2615` · [字段定义](../../DATASET.md)*
