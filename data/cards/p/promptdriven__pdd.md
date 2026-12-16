# promptdriven/pdd

⭐ 1,526 · Markdown · MIT · 推送 2026-12-15 · [GitHub](https://github.com/promptdriven/pdd) · [官网](https://promptdriven.ai) · 组织维护

**提示即源码的开发工作流：先验证提示再生成代码**

PDD（Prompt Driven Development）提供一套以提示文件为源、代码为生成产物的开发方法与工具：在写代码前通过自然语言提示在 agent 内运行并预览应用/CLI/API 行为，确认后再由 agent 生成代码并自动校验代码与提示一致，可生成 PR。它运行在 Claude Code、Codex、Antigravity 等 coding agent 内，通过 npm 或 PyPI 安装 pdd-cli，setup 流程可安装 git、Node.js、GitHub CLI 等依赖，本地使用无需账号，实时预览需登录 promptdriven.ai。MIT 许可。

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

- 提示文件作为源，自动校验生成代码与提示一致
- 编码前在 agent 内运行实时行为预览
- 运行于 Claude Code/Codex/Antigravity，无需新 CLI 工作流
- pdd doctor 排障与 Autopilot 自动处理 GitHub issues

## 适用场景

- 在写代码前用提示预览并验证应用行为
- 让 agent 根据提示生成代码并自动开 PR
- 自动处理 GitHub issues（Autopilot 模式）

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L8:  PDD runs inside Claude Code, Codex, and Antigravity — program and verify behavior in plain English prompts before g
> L30: - **Runs inside your coding agent:** Keep working in Claude Code or Codex — no new harness or CLI workflow to memor

## 星数曲线

```mermaid
xychart-beta
    title "promptdriven/pdd 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 879 --> 1584
    line [937, 938, 990, 1030, 1063, 1094, 1118, 1186, 1219, 1259, 1308, 1322, 1336, 1377, 1416, 1444, 1468, 1480, 1494, 1526]
```

2026-11-17 937 → 2026-12-16 1,526（+589）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `9858acd90d16` · [字段定义](../../DATASET.md)*
