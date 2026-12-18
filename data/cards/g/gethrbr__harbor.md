# gethrbr/harbor

⭐ 92 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/gethrbr/harbor) · [官网](https://gethrbr.com) · 组织维护

**为 AI 编码 agent 提供本地运行的记忆与护栏系统**

Harbor 是在本地运行的工具，为 Claude Code、Codex、Cursor 和 GitHub Copilot 提供规则记忆与护栏：会话结束前捕获 agent 学到的经验，用户审批后成为规则；每次提示前用本地嵌入模型（all-MiniLM-L6-v2）加关键词检索并做倒数排名融合，只有过相似度阈值的规则才注入。护栏在工具调用前按 observe/hold/block 三种模式拦截 shell 命令、文件写入或 MCP 调用。应用、数据库（内嵌 Postgres）与搜索模型均在 127.0.0.1 本地运行，无需 AI key。限制：查找超时约 6 秒即放行，不阻断 agent；护栏自称非安全边界。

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

- 提示前本地混合检索（嵌入+关键词+RRF 融合），无匹配则不注入
- 会话结束时捕获 agent 经验，需用户审批才能成为规则，可撤销
- 护栏支持 observe/hold/block 三模式拦截命令、文件写入与 MCP 调用
- 应用、内嵌 Postgres 与搜索模型全部本地运行，仅监听 127.0.0.1

## 适用场景

- 让多个编码 agent 共享同一套项目规则，避免会话结束就遗忘
- 在 agent 执行危险 shell 命令或文件写入前进行拦截
- 导入仓库已有的 CLAUDE.md、AGENTS.md 规则统一管理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Memory and guardrails for your AI coding agents, running on your own computer.
> L56: 3. connects every coding agent it finds (hooks and an MCP server),
> L109: **Recall, before every prompt.** The prompt hook sends the prompt (secrets redacted first) to the

## 星数曲线

```mermaid
xychart-beta
    title "gethrbr/harbor 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 101
    line [5, 9, 12, 32, 75, 80, 83, 84, 88, 92, 93, 92]
```

2026-12-04 5 → 2026-12-18 92（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `281e2ee92e2d` · [字段定义](../../DATASET.md)*
