# kitfunso/hippo-memory

⭐ 809 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**给编程 Agent 的本地共享记忆库：一次纠正，多端可用**

npm 安装的 CLI 工具，在仓库内建 .hippo/ 记忆库（SQLite + 可提交的 markdown 镜像）。会话结束时用词模式捕捉用户以 always/never/must 说出的规则与错误，下次会话自动加载；默认存储路径零模型调用，检索为无网络的关键词+可选本地嵌入混合搜索。hippo init 为 Claude Code/Codex/Cursor 等装 hooks 或插件，并提供 13 工具的 MCP server。Node.js 22.16+，零运行时依赖；hippo sleep 在设置 key 时调用 Anthropic 或自建 OpenAI 兼容端点。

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

- 会话结束 hook 用词模式捕捉规则与错误，默认零模型调用
- 多 Agent 共读一个 .hippo/ 库，支持导入 CLAUDE.md/.cursorrules/ChatGPT 笔记
- 13 工具的 MCP server 与本地 dashboard、markdown 镜像可 grep/提交
- 记忆衰减/supersede/pin 机制与 outcome 反馈弱化错误记忆

## 适用场景

- 在 Claude Code、Codex、Cursor 等多个编程 Agent 间共享学到的项目规则
- 把团队编码规范沉淀进仓库并在 PR 里评审
- 让纠正过的错误不再在后续会话中重复

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Inspired by the human hippocampus, hippo saves what you teach one coding agent in your repo, and your other agents r
> L26: Storage:       SQLite with markdown mirrors you can read and commit
> L58: `hippo init` creates a `.hippo/` store in the project, adds a short block to an existing `CLAUDE.md` or `AGENTS.md`

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 792 --> 810
    line [794, 795, 794, 793, 795, 796, 799, 801, 802, 803, 805, 807, 808, 809, 809]
```

2026-11-19 794 → 2026-12-18 809（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `38ce8138f11a` · [字段定义](../../DATASET.md)*
