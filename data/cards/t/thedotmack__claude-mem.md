# thedotmack/claude-mem

⭐ 122,829 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护 · 中文 README

**为编码 Agent 提供跨会话持久记忆的工具**

在编码代理旁运行一个观察代理，记录会话中的操作并压缩存储，下个会话开始时注入相关上下文索引，按需加载细节。通过 npx 安装器自动发现并接入本机上的多个代理（Claude Code、Codex、Cursor、OpenCode 等），部分代理仅支持记忆搜索。数据默认存于本地 ~/.claude-mem，云同步可选；记忆提供方可选 claude-mem observer（含 30 天试用）、自有 OpenRouter/Gemini key 或 Anthropic 计划。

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

- 自动捕获会话观察并压缩，下个会话注入分层上下文索引
- mem-search 技能按索引/时间线/详情三步检索项目历史
- My Work 本地页面展示请求、焦点区域、规则与待审卡片
- <private> 块在存储、搜索与同步前被移除

## 适用场景

- 让编码代理在新会话中延续上次的工作上下文
- 跨多个会话检索与回顾项目历史决策与修复记录
- 团队共享代理工作清单与发现（TeamBrain）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L46:  Your coding agent forgets everything between sessions. Claude-Mem remembers for it.
> L104:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L116: The installer sets everything up first, then asks you to sign in to claude-mem in your browser (email magic link, 

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 117170 --> 123343
    line [117684, 117981, 118219, 118425, 118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829]
```

2026-11-16 117,684 → 2026-12-15 122,829（+5,145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `64a4afd10c1c` · [字段定义](../../DATASET.md)*
