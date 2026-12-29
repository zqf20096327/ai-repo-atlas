# qxchuckle/lattice

⭐ 14 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/qxchuckle/lattice) · [官网](https://lattice.qcqx.cn/) · 个人维护 · 中文 README

**本地优先的 AI 辅助研发记忆与工作流层：跨项目跨会话复用**

Lattice 将规范、任务、决策与经验等通常散落在各仓库与会话之间的研发资产，结构化存于本地 `~/.lattice`，通过 CLI、VS Code 扩展与 Web 工作台三种形态供人和 AI 使用。核心机制包括分层规范级联覆盖、11 类检查点的任务生命周期、指纹识别的项目注册与跨仓库关系、本地嵌入加全文索引的 RAG 检索，以及向 Cursor / Claude Code 等注入读写记忆工作流。数据全部留在本机，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层规范（全局/用户/项目）自动级联覆盖
- 11 类检查点记录任务上下文、决策与转折
- 本地嵌入 + 全文索引的 RAG 检索
- `ltc init` 向 Cursor / Claude Code / Qoder / Trae 注入工作流

## 适用场景

- 进入陌生仓库前获取其约定、活跃任务与项目关系
- 跨项目复用规范、决策与历史经验
- 让 AI agent 在工作开始读取记忆、过程中记录、归档时提炼

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: Lattice is a local-first **engineering memory and workflow layer**. It turns specs, tasks, decisions, project relat
> L47: |**Workflow injection**|`ltc init` injects the Lattice workflow into Cursor / Claude Code / Qoder / Trae — read mem

## 星数曲线

```mermaid
xychart-beta
    title "qxchuckle/lattice 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-11-30 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `896c8e3b7e4e` · [字段定义](../../DATASET.md)*
