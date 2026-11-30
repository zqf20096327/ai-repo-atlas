# thedotmack/claude-mem

⭐ 120,645 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护 · 中文 README

**为 AI 编码 agent 提供跨会话持久记忆的插件工具**

Claude-Mem 在本地运行一个 worker 服务，通过 agent 的生命周期 hooks 捕获每次工具调用，由旁路“observer”agent 将活动压缩为简短观察记录并存入本地 SQLite/Chroma，下一次会话开始时注入分层的上下文索引。支持 Claude Code、Codex、Cursor、OpenCode 等多个 agent，部分 agent 仅提供记忆搜索。通过 npx 安装，可选 Claude Code 插件市场方式；提供云端同步、团队共享与隐私标签等配置。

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

- hooks 捕获工具调用，observer agent 生成观察记录并分层注入下个会话
- 本地存储于 ~/.claude-mem（SQLite + FTS5 + Chroma 混合搜索），云同步可选
- 支持多 agent：Claude Code、Codex、Cursor、OpenCode 等 13+ 个
- mem-search 技能按索引→时间线→详情三步检索项目历史

## 适用场景

- 让编码 agent 在新会话中延续上次会话的工作上下文
- 用自然语言搜索过去项目的处理记录
- 团队共享 agent 工作发现与任务清单

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L107:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L243: 1. **Your agent works.** Hooks in your agent hand each tool call (what it reads, edits and runs) to a small local 
> L256: - **Hooks** (`src/cli/hook-command.ts`, one adapter per agent in `src/cli/adapters/`): each agent event runs one s

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 100961 --> 122434
    line [103669, 103983, 104570, 105940, 107497, 108957, 102750, 114814, 115776, 116191, 116535, 116817, 117047, 117324, 117684, 117981, 118219, 118425, 118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645]
```

2026-10-28 103,669 → 2026-11-30 120,645（+16,976）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `043f85b7fbdd` · [字段定义](../../DATASET.md)*
