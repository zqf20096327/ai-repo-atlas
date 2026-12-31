# kitfunso/hippo-memory

⭐ 812 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**为编程 agent 提供跨工具共享的本地记忆存储**

Hippo 是一个编码 agent 记忆工具：当你在某个 agent（如 Claude Code、Codex、Cursor）中纠正一次错误，它通过 hooks 捕获该教训写入项目内 `.hippo/` 存储（SQLite + markdown 镜像），其他 agent 后续读取同一存储。默认路径零模型调用存储记忆，支持关键词与本地嵌入语义召回、错误记忆弱化、新旧替换、每日 git 学习与合并（sleep）。npm 全局安装，Node.js 22.16+，零运行时依赖；嵌入器约 480 MB 可跳过。提供 MCP 服务器（13 个工具）与本地 dashboard。MIT 许可。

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

- 一处纠正、所有 agent 共享：hooks 捕获教训写入 repo 内统一存储
- 默认路径零模型调用存储记忆；本地 Transformers.js 嵌入器支持语义召回
- MCP 服务器暴露 13 个记忆工具，兼容任意 MCP 客户端
- markdown 镜像可 commit/PR 审查，dashboard 本地查看记忆健康

## 适用场景

- 在多个编码 agent 之间切换时保留已纠正的错误与规则
- 团队将记忆 markdown 镜像提交到仓库并在 PR 中审查规则
- 从 CLAUDE.md/.cursorrules/Slack 导入已有的 agent 笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **One memory for every agent you'll ever use.**
> L29: Works with:    Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, Pi, OpenClaw, OpenCode,
> L219: |Any MCP client|`hippo mcp`, 13 tools|

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 795 --> 813
    line [796, 799, 801, 802, 803, 805, 807, 808, 809, 810, 811, 812]
```

2026-12-02 796 → 2026-12-31 812（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `817f3fd7caf9` · [字段定义](../../DATASET.md)*
