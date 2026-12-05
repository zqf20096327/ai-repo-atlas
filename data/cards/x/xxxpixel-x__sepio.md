# xxxpixel-x/sepio

⭐ 6 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/xxxpixel-x/sepio) · 个人维护 · 中文 README

**多 AI 协作桌面工作区：多个 AI 同空间讨论分工并共改一个项目**

本地优先的 Electron 桌面应用，将 Claude Code、Codex、DeepSeek Harness、Gemini CLI、内嵌 pi agent 及自定义 ACP agent 放入同一空间协作。提供两种模式：Chat Space 轮流对话共创，Task Space 将决策转为带依赖追踪的多轮执行图（计划/评审/执行/验证角色，git worktree 隔离并行）。内置结构化 Space Memory 管理共识与上下文预算，支持从其他 AI 工具导入会话续接。人工通过权限级别、命令批准卡与 diff 批注保持控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一文件夹接入多种 AI 引擎：本地 CLI、API 模型、内嵌 pi、自定义 ACP
- Chat Space 与 Task Space 双模式，任务轮含计划/评审/执行/验证角色
- 结构化 Space Memory 与滚动 recap、自动会话交接管理上下文
- 从 Claude Code、Codex、ChatGPT 等导入会话并续接

## 适用场景

- 让一个 AI 出方案、其他 AI 评审并实现同一项目
- 把在其他 AI 工具里进行到一半的对话导入继续开发
- 多轮重构任务用隔离 worktree 并行分工执行

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A local-first multi-AI collaborative desktop workspace.** Sepio brings **Claude Code**, **Codex**, **Gemini**, **D
> L50: |Connection Type|Supported Engines & Models|How It Connects|
> L52: |**Local CLI Tools**|**Claude Code**, **Codex**, **DeepSeek Harness** (`dsh`), **Gemini CLI**|Uses your existing CL

## 星数曲线

```mermaid
xychart-beta
    title "xxxpixel-x/sepio 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 5 --> 8
    line [7, 6, 6]
```

2026-11-30 7 → 2026-12-05 6（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `2794666abc54` · [字段定义](../../DATASET.md)*
