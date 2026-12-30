# wanshuiyin/Auto-claude-code-research-in-sleep

⭐ 21,467 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) · 个人维护 · 中文 README

**科研人员的 Markdown 技能集：让 LLM agent 自主跑 ML 研究流程**

ARIS 是一套纯 Markdown 格式的 agent 技能（88 个 SKILL.md），安装到 Claude Code 等编码 agent 后执行自主 ML 研究工作流：读论文找弱点、生成改进想法、运行实验、撰写论文与 rebuttal、生成幻灯片。核心机制是跨模型评审：执行模型与独立评审模型（默认 Codex MCP）配对以避免单模型自评盲区。无框架、无数据库、无 Docker 依赖，可换用 Codex CLI、Cursor 等其他 agent；另提供 CLI 与多平台插件打包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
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

- 88 个纯 Markdown 技能，无框架/数据库/Docker 依赖
- 跨模型评审循环：执行与评审由不同模型承担
- 覆盖文献→想法→实验→论文→rebuttal→幻灯片全流程
- 可替换运行于 Claude Code/Codex CLI/Cursor 等多种 agent

## 适用场景

- 睡前给出研究方向，让 agent 夜间跑完实验并整理结果
- 针对一篇论文加代码库，生成针对性改进想法并验证
- 收到审稿意见后自动起草符合字数限制的 rebuttal
- 跨会话保存论文、想法与失败实验的研究记忆库

## 场景标签

`工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L9: 🌱 *ARIS is a methodology, not a platform. What matters is the research workflow — take it wherever you go.*
> L11: 💡 *Use ARIS as a skill-based workflow in Claude Code / Codex CLI / Cursor / Trae / Antigravity / GitHub Copilot CLI
> L27: > 🌙 **Let Claude Code do research while you sleep.** Wake up to find your paper scored, weaknesses identified, expe

## 星数曲线

```mermaid
xychart-beta
    title "wanshuiyin/Auto-claude-code-research-in-sleep 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 19968 --> 21603
    line [20104, 20206, 20302, 20371, 20416, 20465, 20499, 20552, 20667, 20722, 20768, 20793, 20821, 20885, 20935, 21009, 21054, 21070, 21094, 21143, 21197, 21256, 21295, 21325, 21355, 21386, 21467]
```

2026-12-01 20,104 → 2026-12-30 21,467（+1,363）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `9cd654b64b98` · [字段定义](../../DATASET.md)*
