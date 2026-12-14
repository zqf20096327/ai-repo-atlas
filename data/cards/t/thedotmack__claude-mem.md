# thedotmack/claude-mem

⭐ 122,733 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**给 AI 编码代理提供跨会话持久记忆的插件工具**

Claude-Mem 在编码代理旁运行一个观察代理，记录会话中的操作并压缩为记忆，下次会话自动注入上下文索引，按需展开细节。安装器自动发现本机支持的代理并注册钩子；本地数据存于 ~/.claude-mem，云同步为可选。默认经 npx 安装并含 worker 服务与本地 Web 界面（My Work）。npm 全局安装仅得到 SDK/库，不注册钩子。提供 30 天观察者试用，之后可回落到用户自有 Anthropic 计划或 OpenRouter/Gemini key。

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

- 会话观察自动记录并压缩为跨会话记忆，下次会话注入索引
- 支持 Claude Code、Codex、OpenCode 等 13+ 代理；部分代理仅支持记忆搜索
- mem-search 技能按索引/时间线/详情三步检索项目历史
- My Work 本地页面：焦点区域、请求列表、规则审批与回顾栈

## 适用场景

- 让 Claude Code 新会话延续上次会话的修复记录与决策
- 在多个代理之间共享同一份项目记忆
- 用自然语言检索过去的项目工作历史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L50:  Your coding agent forgets everything between sessions. Claude-Mem remembers for it.
> L108:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L215: - 🧠 **The next session starts where the last one left off.** Each session opens with a compact index of past obser

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 116784 --> 123273
    line [117324, 117684, 117981, 118219, 118425, 118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733]
```

2026-11-15 117,324 → 2026-12-14 122,733（+5,409）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `df8ce38ccc81` · [字段定义](../../DATASET.md)*
