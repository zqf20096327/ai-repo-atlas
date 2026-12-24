# wanshuiyin/Auto-claude-code-research-in-sleep

⭐ 21,256 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) · 个人维护 · 中文 README

**让 LLM 编码代理自动做 ML 研究的 Markdown 技能集**

ARIS 是一套仅由 Markdown 构成的技能/工作流，装入 Claude Code、Codex CLI、Cursor、OpenClaw 等 LLM 代理后，形成'执行者驱动、独立模型评审'的跨模型循环，覆盖想法发现、实验自动化与迭代评审。作者强调其为方法论而非平台，无框架绑定；另提供独立 CLI（ARIS-Code）、Claude Code/Codex/DeepSeek Harness 插件，以及多代理团队版 SuperARIS。使用依赖所宿主的编码代理及其模型账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 46,84 位贡献者
- 涨星:近 1 天 **+62**(自 20261016 起算)
- 安装:npm 包 `@google/gemini-cli` 月下载 1,647,448
- 平台:WINDOWS / MACOS · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 纯 Markdown 技能，82-83 个技能可装入多种编码代理
- 跨模型评审循环：执行者运行、独立模型（默认 Codex MCP）评审
- 多形态分发：skills、ARIS-Code CLI、多平台插件、SuperARIS 多代理团队版
- codex-cli 0.154 移除 mcp-server 后改用内置 codex exec 桥接

## 适用场景

- 让编码代理在夜间自动跑 idea 发现与实验循环
- 在 Claude Code/Codex CLI 中接入独立的模型评审关卡
- 用 SuperARIS 让多个代理并行做工程与写作并跨会话保留项目记忆

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 🌱 *ARIS is a methodology, not a platform. What matters is the research workflow — take it wherever you go.*
> L11: 💡 *Use ARIS as a skill-based workflow in Claude Code / Codex CLI / Cursor / Trae / Antigravity / GitHub Copilot CLI
> L13: 📦 *Those are the skills installed directly. Want it in one command? ARIS also ships as a standalone CLI and as plug

## 星数曲线

```mermaid
xychart-beta
    title "wanshuiyin/Auto-claude-code-research-in-sleep 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19496 --> 21416
    line [19656, 19889, 19953, 20008, 20050, 20104, 20206, 20302, 20371, 20416, 20465, 20499, 20552, 20667, 20722, 20768, 20793, 20821, 20885, 20935, 21009, 21054, 21070, 21094, 21143, 21197, 21256]
```

2026-11-25 19,656 → 2026-12-24 21,256（+1,600）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `02cb049341b7` · [字段定义](../../DATASET.md)*
