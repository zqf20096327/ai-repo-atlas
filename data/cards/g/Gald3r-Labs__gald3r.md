# Gald3r-Labs/gald3r

⭐ 30 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Gald3r-Labs/gald3r) · [官网](https://www.gald3r.ai/) · 组织维护

**给 AI 编码工具提供共享任务板/持久记忆的引擎**

gald3r 是一个 CLI 引擎，把任务、bug、约束与计划存入 PostgreSQL 项目板，供多个 AI 编码工具（Claude Code、Cursor、Copilot 等 22 个平台）读写，避免每个会话重复交代上下文。确定性引擎零 LLM 调用，支持 review 门控、验收清单、升级迁移与 headless 驱动工具执行自主流水线。以各平台预编译安装包分发，需 PostgreSQL 存储。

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

- PostgreSQL 共享任务板，跨多个 AI 编码工具读写任务/bug/约束/计划
- 确定性引擎零 LLM 调用，支持 headless 驱动 Claude Code/Cursor 自主流水线
- 支持 22 个平台，一条 gald3r platform install 命令生成对应文件
- 提供 gald3r upgrade 升级迁移与备份机制

## 适用场景

- 在 Cursor 与 Claude Code 之间保持同一份任务与约束
- 管理无人值守的自主编码流水线与 review 门控
- 为项目沉淀长期约束与计划，防止 AI 会话失忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  gald3r — give your AI coding tools one shared brain
> L121: gald3r keeps your project board in PostgreSQL. Every AI coding tool you use reads
> L214: gald3r doesn't just live *inside* Claude Code and Cursor — it can drive them headlessly for

## 星数曲线

```mermaid
xychart-beta
    title "Gald3r-Labs/gald3r 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-06", "2026-12-19"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-20 28 → 2026-12-19 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `10ff27c92916` · [字段定义](../../DATASET.md)*
