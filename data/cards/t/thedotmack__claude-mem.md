# thedotmack/claude-mem

⭐ 122,159 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**为编码 agent 提供跨会话持久记忆的插件**

Claude-Mem 在用户使用的编码 agent 旁运行一个观察 agent：通过生命周期钩子把每次工具调用交给本地 worker，由 observer 压缩为观察记录并写入本地 `~/.claude-mem`（SQLite+FTS5、Chroma 向量库混合检索），下次会话自动注入压缩索引，agent 按需取回细节。通过 npx 安装器或 Claude Code 插件市场安装，支持 13+ 个 agent；部分 agent 仅支持记忆搜索。云端同步与托管 observer 为付费/试用项目，可配置自备模型 key 或跳过登录。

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

- 钩子捕获工具调用，第二个 agent 生成观察记录并注入后续会话
- 本地存储于 ~/.claude-mem，SQLite FTS5 与 Chroma 向量库混合检索
- 支持 Claude Code、Codex、Cursor、OpenCode 等 13+ agent，部分仅支持搜索
- 分层渐进式上下文注入，可查看每层 token 开销

## 适用场景

- 让编码 agent 在新会话延续上次工作进展
- 用自然语言检索项目历史里做过的修改与决策
- 团队间共享 agent 工作记录与评审队列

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
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 114096 --> 122718
    line [114814, 115776, 116191, 116535, 116817, 117047, 117324, 117684, 117981, 118219, 118425, 118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122000]
```

2026-11-08 114,814 → 2026-12-08 122,000（+7,186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `3d7c255b2ffb` · [字段定义](../../DATASET.md)*
