# Gald3r-Labs/gald3r

⭐ 31 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Gald3r-Labs/gald3r) · [官网](https://www.gald3r.ai/) · 组织维护

**给多个 AI 编码工具共享同一任务与约束看板的 CLI 套件**

在项目内放置一个持久化的共享"大脑"：任务、bug、计划与约束记录保存在 PostgreSQL 看板中，各 AI 编码工具（Claude Code、Cursor 等 22 个保留平台）通过引擎读写同一批记录，避免每次会话重复交代上下文。核心是一个零 LLM 调用的确定性 CLI 引擎，另提供 Throne 图形界面与多代理协作房间基础功能；支持 OpenAI 兼容的本地后端诊断、工作树管理与版本升级导入。Windows 提供 MSI 安装器，macOS/Linux 提供安装包与压缩档，需 PostgreSQL 数据库。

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

- 22 个 AI 编码平台共享同一 PostgreSQL 任务/bug 看板
- 确定性引擎零 LLM 调用，`gald3r doctor` 提供健康检查
- 可无头驱动 Claude Code 与 Cursor 做自主流水线，`init-providers` 自动发现本地 Ollama 模型
- 提供 `gald3r upgrade --dry-run` 升级预演与数据库备份流程

## 适用场景

- 在多个 AI 编码工具间切换时保留项目决策与约束
- 用同一看板协调多个代理同时处理任务与 bug
- 本地/云端模型后端按需接入的自主编码流水线

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L117: gald3r keeps your project board in PostgreSQL. Every AI coding tool you use reads
> L166: The 22 retained platforms share a task board and bug tracker. The list also preserves the version 5 guides. For re
> L211: autonomous pipelines, and it talks straight to your model backend of choice, local or cloud:

## 星数曲线

```mermaid
xychart-beta
    title "Gald3r-Labs/gald3r 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-23", "2026-12-31"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-12-02 28 → 2026-12-31 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4d58b32bd41e` · [字段定义](../../DATASET.md)*
