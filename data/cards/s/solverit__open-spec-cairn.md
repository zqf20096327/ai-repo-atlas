# solverit/open-spec-cairn

⭐ 3 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/solverit/open-spec-cairn) · 个人维护

**为 OpenSpec 与 AI 编码代理添加项目记忆的知识管理插件**

以 Markdown 文件形式把工程决策记录在代码仓库中：每个 OpenSpec 变更保留 memory.md 工作笔记，归档后可沉淀为 wiki 或 ADR，全部随 Git 提交评审。任务开始前代理通过 INDEX.md 索引检索相关决策（首轮限五页），无需额外服务器或数据库，基础插件不依赖 Node.js/npm。需配合 Codex、Claude Code、OpenCode 等支持文件访问的编码代理使用，另提供离线 ZIP 安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 决策记录以 Markdown 存于 Git，移除插件后仍可用文本编辑器读取
- INDEX.md 两级索引驱动代理按需检索，首轮最多读取五页
- 归档时 memory.md 随变更移动，wiki/ADR 链接回溯原始证据
- Maintain 流程以只读报告检查过时与重复的知识页面

## 适用场景

- 让新会话中的 AI 代理直接引用团队已做的技术决策
- 在 Git diff 中随代码一起评审代理记录的工程笔记
- 定期清理 wiki 中过时或重复的实践指南

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Keep the reasons behind engineering decisions alongside your code.** Cairn adds project memory to OpenSpec using p
> L45: ## Install with your coding agent
> L47: Open your project in Codex, Claude Code or OpenCode and send your agent this message.

## 星数曲线

```mermaid
xychart-beta
    title "solverit/open-spec-cairn 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cd16060df6b3` · [字段定义](../../DATASET.md)*
