# kitfunso/hippo-memory

⭐ 812 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**为多编码 Agent 提供共享本地记忆库的工具**

Hippo 将用户教给某一编码 Agent 的规则与教训写入仓库内的 .hippo/ 存储（SQLite 加可提交的 markdown 镜像），其余 Agent 读取同一存储。通过 hooks 捕获纠正、按关键词或本地嵌入语义检索、以结果反馈弱化错误记忆，并提供 13 个 MCP 工具、本地 dashboard、Git 历史学习与 sleep/merge 等维护命令。默认存取零模型调用，三条命令在设置 ANTHROPIC_API_KEY 或自配 OpenAI 兼容端点时才调用模型。需 Node.js 22.16+，经 npm 全局安装。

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

- 一次写入、多个 Agent 共读的仓库级记忆存储（SQLite + markdown 镜像）
- 通过 hooks 自动捕获纠正，每条 prompt 按相关性附最多 5 条记忆
- 默认路径零模型调用，本地 Transformers.js 嵌入可选安装
- 为 Claude Code/Codex/Cursor 等 15+ Agent 提供 hooks、插件或 MCP 接入

## 适用场景

- 在 Claude Code、Codex、Cursor 之间切换而不丢失已教的规则
- 团队将记忆 markdown 提交入库并在 pull request 中评审
- 统计并减少编码 Agent 重复已纠正错误的次数

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Inspired by the human hippocampus, hippo saves what you teach one coding agent in your repo, and your other agents r
> L32: Storage:       SQLite with markdown mirrors you can read and commit
> L219: |Any MCP client|`hippo mcp`, 13 tools|

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 798 --> 813
    line [799, 801, 802, 803, 805, 807, 808, 809, 810, 811, 812, 812]
```

2026-12-03 799 → 2027-01-01 812（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `008173153497` · [字段定义](../../DATASET.md)*
