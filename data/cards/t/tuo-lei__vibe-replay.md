# tuo-lei/vibe-replay

⭐ 40 · TypeScript · MIT · 推送 2026-11-08 · [GitHub](https://github.com/tuo-lei/vibe-replay) · [官网](https://vibe-replay.com) · 个人维护

**给开发者的 AI 编码会话回放与本地分析工具**

将 Claude Code、Cursor、Codex 等多种 AI 编码工具的会话 JSONL 转为单个自包含 HTML 的动画式可交互回放文件，覆盖提示、思考块、工具调用与代码 diff。附带本地仪表盘：跨项目会话汇总、活动热力图、成本与 token 分析；支持远程 SSH 来源读取、端到端加密的只读实时分享（relay）、Claude Code 插件与 Agent Skills 安装方式，以及内嵌 Pi 运行时的 AI Studio/Ask Replay 本地分析功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 npx 命令生成自包含 HTML 交互式回放（1×/5×/10× 播放）
- 本地仪表盘：活动热力图、成本/token 统计、项目与工具/MCP 维度过滤
- 远程 SSH 会话源与端到端加密 WebSocket 只读实时分享
- 可作 Claude Code 插件或 Agent Skills（SKILL.md）安装

## 适用场景

- 回放并复盘自己的 AI 编码会话，查看每步工具调用与推理
- 在 PR 中附带回放，让评审者看到改动背后的过程
- 统计多工具、多项目的 AI 编码成本与 token 消耗
- 通过只读分享链接让队友浏览远程机器上的会话

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L7: Turn Claude, Cursor, Codex, OpenCode, Hermes, Muse, Pi, and Grok Bot sessions into shareable, interactive replays — 
> L15: One command. One self-contained HTML file. Every prompt, every thought, every tool call — animated, searchable, and
> L33: Launch with `npx vibe-replay -d` and see every Claude, Cursor, Codex, OpenCode, Hermes, Muse, Pi, and Grok Bot sess

## 星数曲线

```mermaid
xychart-beta
    title "tuo-lei/vibe-replay 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-12-05", "2026-12-07"]
    y-axis "stars" 37 --> 41
    line [38, 39, 38, 39, 40, 40]
```

2026-11-07 38 → 2026-12-07 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d94ffc60231e` · [字段定义](../../DATASET.md)*
