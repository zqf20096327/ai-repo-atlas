# thedotmack/claude-mem

⭐ 121,535 · TypeScript · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护 · 中文 README

**为 AI 编码 agent 提供跨会话持久记忆的工具**

在编码 agent 旁运行一个本地 worker 与观察者 agent，通过生命周期钩子捕获每次工具调用，由观察者生成观察记录，下次会话注入紧凑索引并按需取回细节。支持通过 `--ide` 适配 Claude Code、Codex、OpenCode、Cursor 等 10 余种 agent；部分 agent 仅提供记忆搜索。本地数据存于 `~/.claude-mem`，云同步与托管观察者为可选付费项，可经 `--provider` 参数跳过登录。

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

- 会话结束自动生成观察摘要，下次会话以索引方式渐进注入
- mem-search 技能按索引→时间线→详情三步检索项目历史
- SQLite + FTS5 与 Chroma 向量数据库的混合搜索架构
- `<private>` 标签内容不存储

## 适用场景

- 让编码 agent 在项目第二次会话直接接续上次工作
- 用自然语言检索过往会话中处理过的问题与决策
- 团队共享工作区归档与互相查看发现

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
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 100872 --> 123413
    line [107497, 108957, 102750, 114814, 115776, 116191, 116535, 116817, 117047, 117324, 117684, 117981, 118219, 118425, 118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535]
```

2026-11-01 107,497 → 2026-12-04 121,535（+14,038）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `505370b67361` · [字段定义](../../DATASET.md)*
