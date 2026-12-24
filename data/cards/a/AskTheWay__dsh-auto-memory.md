# AskTheWay/dsh-auto-memory

⭐ 139 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/AskTheWay/dsh-auto-memory) · 个人维护 · 中文 README

**为 DeepSeek Harness agent 提供零服务的持久记忆插件**

DeepSeek Harness（dsh）的原生记忆插件：模型通过 memory_write/read/list/search/delete 工具读写以 Markdown 文件存储的记忆，每次请求按字节预算自动注入索引到系统提示。核心机制包括四态信任机（candidate/verified/disputed/superseded）与逐字证据引用、注入审计日志与召回漏斗、记忆有效期 validUntil、工作区/用户双层作用域防跨项目泄漏。存储为普通 Markdown 文件，无服务器、无嵌入向量。以 dsh plugin 命令安装，提供 dsh Web UI 面板管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四态信任机：记忆默认为 candidate，仅用户可在面板授予 verified，带逐字证据引用校验
- 记忆存储为 $DSH_HOME/memory/ 下的 Markdown 文件，可手动编辑、grep、git 管理，零服务器零嵌入
- 支持从 Claude Code 双向导入/导出记忆，并可导出为 AGENTS.md 片段
- 注入审计：召回漏斗、健康看板、每条注入均记录日志

## 适用场景

- 让编码 agent 跨会话记住用户身份、偏好与项目经验
- 对自动注入模型上下文的记忆做信任审核与卫生管理
- 从 Claude Code 迁移既有记忆并在不同工具间携带

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: > DeepSeek Harness — native,
> L17: dsh plugin --profile web add dsh-auto-memory
> L73: `dsh-auto-memory` closes that gap natively:

## 星数曲线

```mermaid
xychart-beta
    title "AskTheWay/dsh-auto-memory 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24"]
    y-axis "stars" 136 --> 148
    line [137, 138, 137, 139, 140, 142, 144, 145, 146, 147, 140, 142, 137, 137]
```

2026-11-25 137 → 2026-12-24 137（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c6d94e81d37c` · [字段定义](../../DATASET.md)*
