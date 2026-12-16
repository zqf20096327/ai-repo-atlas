# wanshuiyin/Auto-claude-code-research-in-sleep

⭐ 20,885 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) · 组织维护 · 中文 README

**让 LLM agent 自主做 ML 研究的 Markdown 技能工作流集**

ARIS 是一套仅由 Markdown 组成的技能/工作流集合，用于让编码类 agent（Claude Code、Codex CLI、Cursor 等）自主执行 ML 研究流程：跨模型交叉评审循环、研究想法发现、实验自动化。定位为方法论而非平台，无框架依赖，可安装到多种 agent CLI 中使用；另提供独立打包的 ARIS-Code CLI 与多款插件分发形式，执行者由独立模型（默认 Codex MCP）评审，支持不依赖 Claude/OpenAI API 的模型组合。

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

- 仅 Markdown 的技能集（82/83 个 skills），无框架锁定
- 跨模型评审循环：执行者由独立模型（默认 Codex MCP）评审
- 支持 Claude Code / Codex CLI / Cursor / OpenClaw 等多种 agent 宿主
- SuperARIS 多 agent 团队模式与项目文件跨会话记忆

## 适用场景

- 让 agent 在夜间自主运行 ML 实验与评审流程
- 用多个模型组合做研究想法发现与交叉评审
- 在不依赖 Claude/OpenAI API 的模型组合上跑研究工作流

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: 🌱 *ARIS is a methodology, not a platform. What matters is the research workflow — take it wherever you go.*
> L11: 💡 *Use ARIS as a skill-based workflow in Claude Code / Codex CLI / Cursor / Trae / Antigravity / GitHub Copilot CLI
> L13: 📦 *Those are the skills installed directly. Want it in one command? ARIS also ships as a standalone CLI and as plug

## 星数曲线

```mermaid
xychart-beta
    title "wanshuiyin/Auto-claude-code-research-in-sleep 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 19150 --> 21042
    line [19307, 19386, 19438, 19479, 19527, 19555, 19598, 19656, 19889, 19953, 20008, 20050, 20104, 20206, 20302, 20371, 20416, 20465, 20499, 20552, 20667, 20722, 20768, 20793, 20821, 20885]
```

2026-11-17 19,307 → 2026-12-16 20,885（+1,578）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `08c796de6342` · [字段定义](../../DATASET.md)*
