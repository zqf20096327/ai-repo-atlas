# thedotmack/claude-mem

⭐ 122,626 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**给编码 Agent 跨会话保存记忆的持久化上下文工具**

Claude-Mem 在编码 Agent 运行时旁边另起一个记录代理，捕获会话中的操作观察，用模型压缩后存入本地 ~/.claude-mem，下个会话以分层索引注入相关上下文，按需展开细节。支持 Claude Code、Codex、Cursor、OpenCode 等 13+ Agent，部分客户端仅可搜索记忆不被记录。提供 My Work 网页查看请求与规则、mem-search 三步检索、隐私块过滤、团队共享（TeamBrain）与可选云同步。经 npx 或 Claude Code 插件市场安装；npm -g 仅装 SDK 库。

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

- 会话观察自动捕获与压缩，新会话注入分层记忆索引
- mem-search 按索引→时间线→详情三步检索历史
- 支持多个记忆提供方：本地 observer、OpenRouter/Gemini key 或 Anthropic 计划
- My Work 本地网页：请求跟踪、规则建议、审查卡片

## 适用场景

- 让 Claude Code 新会话自动接续上次工作的上下文
- 跨多个 Agent 工具查询项目历史与过往决策
- 团队通过 TeamBrain 共享工作清单

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L50:  Your coding agent forgets everything between sessions. Claude-Mem remembers for it.
> L108:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L118: The installer finds the agents on your machine and asks which ones to set up. Then just start working: observation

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1b3a59780a38` · [字段定义](../../DATASET.md)*
