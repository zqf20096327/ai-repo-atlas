# Gald3r-Labs/gald3r

⭐ 31 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Gald3r-Labs/gald3r) · [官网](https://www.gald3r.ai/) · 组织维护

**给多种 AI 编码工具共享同一任务/约束记忆的开发工具**

gald3r 是一个 CLI 工具套件，在项目中建立持久化任务板（PostgreSQL），让多个 AI 编码工具（Claude Code、Cursor 等）读写同一份任务、bug、计划与约束记录，避免每个会话重复交代上下文。提供 Windows MSI/ZIP、macOS pkg、Linux tar.gz 安装包，内置确定性引擎执行非 LLM 部分；可 headless 驱动 Claude Code 与 Cursor，并接入本地或云端模型后端。需本地 PostgreSQL 存储看板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PostgreSQL 共享任务板：多 AI 工具读写同一份 tasks/bugs/plans/constraints
- 22 个平台覆盖：`gald3r platform install <name>` 写入对应编辑器读取的文件
- 确定性引擎零 LLM 调用执行任务/bug/升级等流程
- 支持 headless 驱动 Claude Code/Cursor，接入 Ollama/LM Studio/OpenRouter 等后端

## 适用场景

- 在 Cursor 与 Claude Code 之间切换而不丢失项目上下文
- 把任务、bug 与约束持久化供多个 AI agent 共享
- 用 autopilot 循环从看板领取任务自动实现并评审

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L117: gald3r keeps your project board in PostgreSQL. Every AI coding tool you use reads
> L166: The 22 retained platforms share a task board and bug tracker. The list also preserves the version 5 guides. For re
> L210: gald3r doesn't just live *inside* Claude Code and Cursor — it can drive them headlessly for

## 星数曲线

```mermaid
xychart-beta
    title "Gald3r-Labs/gald3r 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-06", "2026-12-23", "2026-12-25"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-11-26 28 → 2026-12-25 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f3c9f9575c8f` · [字段定义](../../DATASET.md)*
