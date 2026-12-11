# thedotmack/claude-mem

⭐ 122,398 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**为编码 agent 提供跨会话持久记忆：自动记录并注入上下文**

通过宿主 agent 的生命周期钩子把每次工具调用交给本地 worker，由第二观察 agent 将会话活动压缩为观察记录，下次会话以紧凑索引形式注入相关上下文，按需加载详情。数据存储在本机 ~/.claude-mem（SQLite+FTS5 与 Chroma 混合检索），云同步需登录为可选功能。支持 Claude Code、Codex、OpenCode 等 13 个 agent；Copilot CLI、Goose、Roo Code、Warp、Zed 仅支持记忆搜索、不记录会话。经 npx 安装器或 Claude Code 插件市场安装。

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

- 钩子捕获工具调用，观察 agent 生成观察记录并在会话开始注入索引
- mem-search 技能按索引→时间线→详情三步检索项目历史
- 本地 worker（SQLite+FTS5+Chroma 混合检索），<private> 块在存储前移除
- 支持 Claude Code 插件市场安装及多 agent --ide 单独安装

## 适用场景

- 让编码 agent 在新会话延续上次会话的进展
- 用自然语言检索团队或个人的项目历史工作记录
- 通过 TeamBrain 共享工作列表与成员发现

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L107:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L119: The installer sets everything up first, then asks you to sign in to claude-mem in your browser (email magic link, 
> L244: 1. **Your agent works.** Hooks in your agent hand each tool call (what it reads, edits and runs) to a small local 

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 115949 --> 122984
    line [116535, 116817, 117047, 117324, 117684, 117981, 118219, 118425, 118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122398]
```

2026-11-12 116,535 → 2026-12-11 122,398（+5,863）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0ebd7ba921d0` · [字段定义](../../DATASET.md)*
