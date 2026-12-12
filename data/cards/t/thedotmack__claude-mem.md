# thedotmack/claude-mem

⭐ 122,536 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护 · 中文 README

**为 coding agent 提供跨会话持久记忆的插件工具**

Claude-Mem 在用户的 coding agent 旁运行一个观察 agent，记录会话中的操作并用 AI 压缩为记忆，下一次会话以紧凑索引形式注入相关上下文，按需展开细节。支持 Claude Code、Codex、Cursor、OpenCode 等 13 个 agent，部分 agent（Copilot CLI、Goose、Roo Code 等）仅支持记忆搜索。通过 npx 安装器或 Claude Code 插件市场部署，记忆默认存于本地 ~/.claude-mem，云同步为可选项；Claude Code 内提供 My Work 工作台页面查看请求、规则与回顾。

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

- 旁路观察 agent 自动记录并压缩会话内容，新会话自动注入上下文索引
- 一个安装器（npx claude-mem install）覆盖 13 个受支持的 agent，可用 --ide 单独安装
- 记忆默认存本地 ~/.claude-mem，云同步 opt-in，<private> 块在存储前移除
- 内置 mem-search 技能按索引/时间线/详情三步检索项目历史

## 适用场景

- 让 Claude Code 的新会话延续上次会话的修复记录与决策
- 在多个 agent 之间共享同一份项目记忆
- 通过 My Work 页面追踪各 agent 的待办与产出

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L50:  Your coding agent forgets everything between sessions. Claude-Mem remembers for it.
> L108:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L215: - 🧠 **The next session starts where the last one left off.** Each session opens with a compact index of past obser

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 116246 --> 123107
    line [116817, 117047, 117324, 117684, 117981, 118219, 118425, 118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536]
```

2026-11-13 116,817 → 2026-12-12 122,536（+5,719）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d29bac6bf5c7` · [字段定义](../../DATASET.md)*
