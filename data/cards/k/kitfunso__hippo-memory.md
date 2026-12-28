# kitfunso/hippo-memory

⭐ 810 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**为多个编码 agent 提供仓库内共享记忆存储的工具**

Hippo 把你纠正某个编码 agent 的经验写入仓库内的 SQLite 存储（附 markdown 镜像），其他 agent 读取同一存储，避免更换 agent 后重复纠错。捕获经会话结束 hook 与词模式匹配完成，默认路径存储记忆不需模型调用；召回支持关键词与本地 Transformers.js 嵌入的语义检索。依赖 Node.js 22.16+、零运行时依赖，通过 npm 全局安装，hippo init 完成项目初始化，hippo doctor 检查安装。README 提供预注册基准测试数据。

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

- 一个存储被 Claude Code、Codex、Cursor、Gemini CLI 等多个 agent 读取
- 默认存储路径零模型调用，markdown 镜像可 grep、提交与评审
- 本地嵌入检索（可选 --no-embeddings 跳过），API 嵌入器为 opt-in
- 提供 dashboard、sleep 合并、supersede 替换与 import 导入既有 agent 笔记

## 适用场景

- 在 Claude Code 中纠正过的错误，换到 Cursor/Codex 后不再重复
- 团队把 markdown 记忆提交进仓库，在 PR 中评审规则
- 通过 dashboard 审查、固定或遗忘各项目的记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Inspired by the human hippocampus, hippo saves what you teach one coding agent in your repo, and your other agents r
> L28: Storage:       SQLite with markdown mirrors you can read and commit
> L187: |Any MCP client|`hippo mcp`, 13 tools|

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-27", "2026-12-28"]
    y-axis "stars" 795 --> 811
    line [796, 799, 801, 802, 803, 805, 807, 808, 809, 810, 810]
```

2026-11-29 796 → 2026-12-28 810（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dfd61ba6da3b` · [字段定义](../../DATASET.md)*
