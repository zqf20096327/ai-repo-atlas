# promptdriven/pdd

⭐ 1,468 · Markdown · MIT · 推送 2026-12-12 · [GitHub](https://github.com/promptdriven/pdd) · [官网](https://promptdriven.ai) · 组织维护

**让开发者用提示词作为源、先验证行为再生成代码的工具**

PDD（Prompt Driven Development）将提示文件视为源代码，代码作为生成产物：开发者在 Claude Code、Codex 或 Antigravity 等编码代理中运行提示，先生成可点击的实时预览来验证行为，确认后由代理生成代码并自动校验代码与提示一致，可开 PR。通过 npm 或 PyPI 安装 pdd-cli，本地使用无需账号，实时预览登录可选；npm 安装需 Node.js 22.16 以上。附用法、提示词指南、7 命令 CLI 参考及 Autopilot 自动处理 GitHub issue 等文档。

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

- 提示词即源、代码为生成产物的开发方法与 CLI
- 在编码代理内运行，编写代码前提供实时行为预览
- 自动校验生成代码与提示一致并可开 PR
- Autopilot 可自动处理 GitHub issue

## 适用场景

- 写代码前先通过提示词预览验证应用、CLI 或 API 行为
- 在 Claude Code/Codex 工作流中生成并校验代码
- 减少错误思路导致的反复重写与评审循环

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L8:  PDD runs inside Claude Code, Codex, and Antigravity — program and verify behavior in plain English prompts before g
> L42:  Or run in your terminal: <code>npm install -g @promptdriven/pdd &amp;&amp; pdd setup</code> · Python/PyPI: <code>u

## 星数曲线

```mermaid
xychart-beta
    title "promptdriven/pdd 星数(近 18 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 883 --> 1521
    line [936, 937, 938, 990, 1030, 1063, 1094, 1118, 1186, 1219, 1259, 1308, 1322, 1336, 1377, 1416, 1444, 1468]
```

2026-11-14 936 → 2026-12-13 1,468（+532）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e736d339da85` · [字段定义](../../DATASET.md)*
