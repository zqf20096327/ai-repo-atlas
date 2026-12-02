# thedotmack/claude-mem

⭐ 120,950 · TypeScript · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**为 coding agent 提供跨会话持久记忆的插件**

Claude-Mem 在用户的编码 agent 旁运行一个记录型 agent：通过生命周期 hooks 捕获每次工具调用，由 observer agent 压缩为观察笔记并存入本地 SQLite/FTS5 与 Chroma 向量库，下次会话注入分层索引，需要时再拉取详情。通过 npx 安装器或 Claude Code 插件市场接入，覆盖 Claude Code、Codex、OpenCode 等 13+ 个 agent；部分 agent 仅支持记忆搜索而不记录会话。数据默认存于本地 ~/.claude-mem，云同步可选；observer 记忆提供 30 天试用，之后回退到用户自有模型 key 或 Anthropic 计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,265 位贡献者
- 涨星:近 1 天 **+217**(自 20261016 起算)
- 安装:npm 包 `claude-mem` 月下载 64,341
- 平台:— · 协议:MCP

## 能力要点

- hooks 捕获工具调用，observer agent 压缩为观察笔记并在下会话注入
- 本地存储于 ~/.claude-mem（SQLite/FTS5 + Chroma 混合检索），云同步可选
- 一个 npx 安装器发现并配置机器上支持的多个 agent
- mem-search 技能按索引→时间线→详情三步检索项目历史

## 适用场景

- 让 Claude Code 在新会话延续上一次的工作进度
- 跨会话检索某项目中处理过的 bug 修复与决策
- 团队通过 TeamBrain 共享工作列表与发现

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L107:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L244: 1. **Your agent works.** Hooks in your agent hand each tool call (what it reads, edits and runs) to a small local 
> L245: 2. **The observer takes notes.** A second agent turns that activity into short observations, and writes a summary 

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 100930 --> 122770
    line [104570, 105940, 107497, 108957, 102750, 114814, 115776, 116191, 116535, 116817, 117047, 117324, 117684, 117981, 118219, 118425, 118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950]
```

2026-10-30 104,570 → 2026-12-02 120,950（+16,380）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `19a36ac86f10` · [字段定义](../../DATASET.md)*
