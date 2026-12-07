# thedotmack/claude-mem

⭐ 122,000 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**为编码 Agent 提供跨会话持久记忆的插件工具**

Claude-Mem 在用户使用的编码 Agent 旁运行第二个观察者 Agent：通过生命周期 hooks 把每次工具调用交给本地 worker，压缩为短观察记录，下次会话启动时注入分层索引，按需展开细节。支持 Claude Code、Codex、Cursor、OpenCode 等 13+ 个 Agent，部分 Agent 仅支持记忆搜索。提供 mem-search 三步检索、TeamBrain 团队共享、Cloud Sync（付费托管）、SQLite+FTS5 与 Chroma 混合检索，密钥可用 <private> 标签排除存储。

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

- hooks 捕获工具调用，观察者 Agent 生成会话观察与摘要
- 分层渐进式上下文注入，仅打开所需详情
- SQLite FTS5 与 Chroma 向量库混合检索
- 支持 13+ 个编码 Agent，含 Claude Code 插件市场安装方式

## 适用场景

- 让编码 Agent 在新会话延续上次的工作上下文
- 用自然语言检索项目历史中的修改记录
- 团队共享 Agent 工作观察与审查队列

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L107:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L244: 1. **Your agent works.** Hooks in your agent hand each tool call (what it reads, edits and runs) to a small local 
> L245: 2. **The observer takes notes.** A second agent turns that activity into short observations, and writes a summary 

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 100825 --> 123925
    line [102750, 114814, 115776, 116191, 116535, 116817, 117047, 117324, 117684, 117981, 118219, 118425, 118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000]
```

2026-11-07 102,750 → 2026-12-07 122,000（+19,250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bc6c4e5340e7` · [字段定义](../../DATASET.md)*
