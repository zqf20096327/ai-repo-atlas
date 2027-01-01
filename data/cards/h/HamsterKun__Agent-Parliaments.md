# HamsterKun/Agent-Parliaments

⭐ 95 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/HamsterKun/Agent-Parliaments) · [官网](https://github.com/HamsterKun/Agent-Parliaments/releases/latest) · 个人维护 · 中文 README

**多 AI Agent 圆桌议会桌面应用：多 Agent 讨论、互评、投票达成共识**

基于 Electron 的桌面应用，让本机已安装的多个编码 Agent（Codex、Claude Code、Antigravity、DeepSeek 等）在同一界面协作：讨论模式下各 Agent 独立提案、交叉评审、按全票/过半等规则表决，通过后交付文档；代码模式下由不同席位规划、改代码、自动跑测试并对照真实 diff 审查；另有群聊模式支持 @ 点名与接力。提供流程编辑器自定义会议环节。依赖本机已装的 Agent CLI，当前仅提供 Windows 安装包，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 独立提案、交叉评审、可配置表决规则（全票/过半/三分之二）
- 代码模式自动运行测试并以真实 diff 为审查依据，不通过自动打回
- 流程编辑器支持积木式自定义会议环节与内置流程复制修改
- 记录仅存本机，Agent 请求不经过项目统计服务器

## 适用场景

- 让多个 AI Agent 背对背出方案并互相挑刺，拿到推敲过的答案
- 组一支 AI 开发组写代码，自动跑测试并审查改动
- 在群聊里给 Agent 分职位，@ 谁谁干活

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19:  Agent Parliaments：多个 Agent 独立提案、交叉评审、全票表决并交付成果；代码模式下规划、实现、运行检查、审查改动后交付
> L156: 除自定义 API 外，以上 Agent 都可以在应用内一键安装，在同一个讨论组或群聊里也会接着上次的对话继续，不用每次从头读起（Kimi Code、Qwen Code、Grok Build 需要命令行支持）。左下角能看到每个 A
> L166: 目前支持 Windows。从 Releases 下载 `Agent-Parliaments-x.y.z-Setup.exe`，双击安装即可；也可以从源码运行（见下方）。

## 星数曲线

```mermaid
xychart-beta
    title "HamsterKun/Agent-Parliaments 星数(近 12 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 104
    line [5, 9, 11, 14, 16, 19, 23, 25, 26, 27, 48, 95]
```

2026-12-14 5 → 2027-01-01 95（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `aa4d0a238352` · [字段定义](../../DATASET.md)*
