# wanshuiyin/Auto-claude-code-research-in-sleep

⭐ 21,584 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) · 组织维护 · 中文 README

**面向科研人员的 Markdown 技能集，让 LLM agent 自主跑研究流程**

ARIS 是一套纯 Markdown（SKILL.md）格式的 agent 技能集，覆盖文献综述、想法发现、实验桥接、跨模型对抗评审、论文写作、rebuttal、演讲与专利起草，共 85 个技能（可选 38 个核心的 --profile core）。执行模型跑流程、独立评审模型打分，默认 Claude Code 执行、Codex MCP 评审；无需数据库、Docker 或平台锁定，通过 git clone 加安装脚本装入 Claude Code/Codex CLI 等任意 agent。部分工作流（功能构建、证明、演讲、海报）为可选安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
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

- 85 个可组合的 Markdown 技能，可独立运行或经 /research-pipeline 串联
- 跨模型对抗评审：执行模型与独立评审模型配对，附 DBLP/CrossRef 反幻觉引用
- Research Wiki 持久研究记忆（纯 Python 标准库，零依赖）
- 11 条替代模型路由，含不需要 Claude/OpenAI API 的组合

## 适用场景

- 让 agent 过夜自主完成从选题到实验的流水线
- 投稿前用跨模型评审循环打磨论文并生成 rebuttal
- 多日数学证明战役与可选 Lean 形式化
- 已有结果时自动生成论文图表与演讲幻灯片

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: 🌱 *ARIS is a methodology, not a platform. What matters is the research workflow — take it wherever you go.*
> L29: > 🌙 **Let Claude Code do research while you sleep.** Wake up to find your paper scored, weaknesses identified, expe
> L31: > 🪶 **Radically lightweight.** ARIS workflows are written in plain Markdown (`SKILL.md`). No database, no Docker, n

## 星数曲线

```mermaid
xychart-beta
    title "wanshuiyin/Auto-claude-code-research-in-sleep 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20174 --> 21712
    line [20302, 20371, 20416, 20465, 20499, 20552, 20667, 20722, 20768, 20793, 20821, 20885, 20935, 21009, 21054, 21070, 21094, 21143, 21197, 21256, 21295, 21325, 21355, 21386, 21467, 21528, 21584]
```

2026-12-03 20,302 → 2027-01-01 21,584（+1,282）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `1f1f05f5d51e` · [字段定义](../../DATASET.md)*
