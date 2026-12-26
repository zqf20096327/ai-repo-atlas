# kitfunso/hippo-memory

⭐ 809 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**给编程 agent 提供跨工具共享记忆库**

以 npm 包形式提供的编程 agent 记忆工具：通过 session-end 钩子捕获用户纠正 agent 时的规则，写入项目内 `.hippo/` 存储（SQLite 加 markdown 镜像，可提交与 review），其他 agent 启动时读取同一存储。召回基于关键词加本地 Transformers.js 嵌入，默认路径存储记忆不经 LLM 调用；`hippo sleep`/`refine` 等三个命令在设置 `ANTHROPIC_API_KEY` 或 OpenAI 兼容端点时调用模型。支持 Claude Code 插件、Gemini CLI 扩展及通用 MCP server（13 个工具）。依赖 Node.js 22.16+，无其他运行时依赖。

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

- 默认路径存储一条记忆零模型调用，嵌入器本地运行（约 480 MB，可 --no-embeddings 跳过）
- 单一存储被多个 agent 共读，支持从 CLAUDE.md、.cursorrules、Slack 等导入既有笔记
- 提供关键词与语义两种召回，`hippo outcome --bad` 可弱化错误记忆
- 本地 dashboard 展示记忆健康度、课程列表与审核队列，支持 Tailscale 远程访问

## 适用场景

- 在 Claude Code、Codex、Cursor 等多个编程 agent 之间共享学到的项目规则
- 将团队约定以 markdown 形式提交并经 pull request 审查
- 从 git 提交历史批量提炼经验教训（hippo learn --git）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Inspired by the human hippocampus, hippo saves what you teach one coding agent in your repo, and your other agents r
> L29: Dependencies:  Zero runtime deps. Node.js 22.16+. Embeddings: `hippo init` installs the local Transformers.js embed
> L185: |Any MCP client|`hippo mcp`, 13 tools|

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-26"]
    y-axis "stars" 795 --> 810
    line [796, 799, 801, 802, 803, 805, 807, 808, 809, 809]
```

2026-11-27 796 → 2026-12-26 809（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `00bd7d85cbc8` · [字段定义](../../DATASET.md)*
