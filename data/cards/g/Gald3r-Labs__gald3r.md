# Gald3r-Labs/gald3r

⭐ 30 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Gald3r-Labs/gald3r) · [官网](https://www.gald3r.ai/) · 组织维护

**给多种 AI 编码工具共享同一项目记忆板的本地引擎**

在本地项目的 PostgreSQL 数据库中维护任务、缺陷、约束与计划记录，供 Claude Code、Cursor 等多个 AI 编码工具通过 CLI 和 Throne 图形界面共同读写，避免每个会话重复交代上下文。引擎本身零 LLM 调用执行确定性操作，支持预算上限设置、并行 swarm 工作流、中断恢复、headless 驱动编码代理，并可经 openai_compat 接入本地或云端模型后端。提供 Windows/macOS/Linux 安装包。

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

- CLI 与 Throne 共享同一 PostgreSQL 项目板，22 个平台读写同一记录
- 确定性引擎零 LLM 调用执行任务管理，支持 token/USD 预算上限
- 可 headless 驱动 Claude Code 与 cursor-agent 实现自主流水线
- 支持 Ollama/LM Studio/OpenRouter 等本地与云端模型后端

## 适用场景

- 在多个 AI 编码工具间保持任务、约束与决策记录同步
- 为 AI 代理设定 token 与费用上限后执行排程任务
- 本地离线场景下让编码代理使用本地模型工作

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L119: gald3r keeps your project board in PostgreSQL. Every AI coding tool you use reads
> L212: gald3r doesn't just live *inside* Claude Code and Cursor — it can drive them headlessly for

## 星数曲线

```mermaid
xychart-beta
    title "Gald3r-Labs/gald3r 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-03", "2026-12-06", "2026-12-20"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-21 28 → 2026-12-20 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0b5472e4515b` · [字段定义](../../DATASET.md)*
