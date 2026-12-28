# aerovato/operator-memory

⭐ 547 · TypeScript · BSD-3-Clause · 推送 2026-12-27 · [GitHub](https://github.com/aerovato/operator-memory) · 组织维护

**为编码 agent 提供自维护 Markdown 记忆库的上下文引擎**

面向编码 agent 的上下文/记忆系统：agent 工作过程中自动生成并维护规格、决策、标准、研究记录等 Markdown 文档，存于项目内（.operator/、.operator-shared/）与用户级（~/.operator/user/）三个分区；每次会话按 consult-build-update 循环读取与更新知识，替代 RAG 检索路径。无后台进程、无嵌入模型、无向量数据库。通过 npm 安装的 Operator Helper 管理，为 Claude Code、Codex、OpenCode、DeepSeek 等 harness 提供适配器。作者已宣布停止开发，源码以 BSD 3-Clause 维持可用并欢迎 fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 自动记录 specs、决策、标准与研究为可读 Markdown
- 三区分区存储：私有项目知识、随仓库共享知识、跨项目个人规则
- 无嵌入/向量库/后台进程/模型配置的零基础设施设计
- 提供 Claude Code、Codex、OpenCode、DeepSeek、Kiro 等 harness 适配器

## 适用场景

- 让编码 agent 在多次会话间保留架构决策与项目规范
- 团队通过 Git 共享 agent 沉淀的项目知识
- 避免新会话重复探索代码库浪费 token

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: ### Operator Memory: The self-improving context engine for coding agents.
> L43: |Harness|Status|Install|
> L45: |Claude Code (CLI + Desktop)|🟢 Fully Supported|`operator-helper install claude-code`|

## 星数曲线

```mermaid
xychart-beta
    title "aerovato/operator-memory 星数(近 20 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 527 --> 548
    line [528, 529, 530, 531, 532, 533, 534, 536, 535, 537, 535, 537, 541, 542, 544, 545, 547, 546, 547, 547]
```

2026-11-29 528 → 2026-12-28 547（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e4b7f5e11db3` · [字段定义](../../DATASET.md)*
