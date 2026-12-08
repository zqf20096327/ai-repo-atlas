# promptdriven/pdd

⭐ 1,336 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/promptdriven/pdd) · [官网](https://promptdriven.ai) · 组织维护

**让提示词作为源代码的开发方法：先跑提示再生成代码**

Prompt Driven Development 是一种开发方法与配套 CLI 工具（pdd-cli）：以提示文件为源，在生成代码之前通过可点击的实时预览验证行为，再用编码 agent 生成代码并对照提示做自动校验，可开 PR。工具运行于 Claude Code、Codex、Antigravity 等 agent 内部，无需单独记忆新工作流。本地使用不需账号，实时预览需在 promptdriven.ai 登录 GitHub 账号。npm 与 PyPI 均提供安装，要求 Node.js 22.16+。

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

- 代码生成前可通过提示直接预览应用/CLI/API 行为
- 自动校验生成的代码与提示文件一致
- 运行于 Claude Code/Codex/Antigravity 内部，含 7 命令 CLI
- Autopilot 支持自动处理 GitHub issues

## 适用场景

- 在写代码前先验证功能设计想法
- 让 agent 按提示生成代码并自动开 PR
- 减少提示出错导致的返工循环

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L8:  PDD runs inside Claude Code, Codex, and Antigravity — program and verify behavior in plain English prompts before g
> L42:  Or run in your terminal: <code>npm install -g @promptdriven/pdd &amp;&amp; pdd setup</code> · Python/PyPI: <code>u

## 星数曲线

```mermaid
xychart-beta
    title "promptdriven/pdd 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 892 --> 1376
    line [932, 934, 935, 936, 937, 938, 990, 1030, 1063, 1094, 1118, 1186, 1219, 1259, 1308, 1322, 1336, 1336]
```

2026-11-08 932 → 2026-12-08 1,336（+404）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `da668640084e` · [字段定义](../../DATASET.md)*
