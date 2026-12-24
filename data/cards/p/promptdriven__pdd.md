# promptdriven/pdd

⭐ 1,699 · Markdown · MIT · 推送 2026-12-23 · [GitHub](https://github.com/promptdriven/pdd) · [官网](https://promptdriven.ai) · 组织维护

**面向编码 Agent 的提示驱动开发 CLI：提示为源码先生成代码**

PDD 提供一套提示驱动开发工作流与 CLI 工具（pdd-cli）：提示文件作为源头，用户先在 Claude Code、Codex 或 Antigravity 等编码 Agent 中运行和预览提示（应用/CLI/API 预览），调整后再由 Agent 生成代码，并通过自动检查验证代码与提示一致，可开启 PR。安装走 npm（需 Node.js 22.16+）或 PyPI/pip/uv；云端功能（Prompt Interpreter、PDD Cloud）需 GitHub 登录申请访问，pdd lint 等离线检查无需账号；`pdd setup` 自动安装 git、GitHub CLI、技能与 MCP 工具等依赖。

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

- 提示文件作为源头，Agent 生成代码并自动验证一致性
- 编码前可从提示生成可点击的实时预览
- 运行于 Claude Code / Codex / Antigravity，提供 /pdd 技能与 MCP 工具
- 提供 pdd doctor 自检、Autopilot 自动处理 GitHub issues

## 适用场景

- 写代码前先通过提示预览验证想法，减少返工
- 让编码 Agent 按提示生成并通过验证的代码 PR
- 自动处理 GitHub issues 的开发流程

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L8:  PDD runs inside Claude Code, Codex, and Antigravity — program and verify behavior in plain English prompts before g
> L42:  Or run in your terminal: <code>npm install -g @promptdriven/pdd &amp;&amp; pdd setup</code> · Python/PyPI: <code>u

## 星数曲线

```mermaid
xychart-beta
    title "promptdriven/pdd 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 862 --> 1775
    line [938, 990, 1030, 1063, 1094, 1118, 1186, 1219, 1259, 1308, 1322, 1336, 1377, 1416, 1444, 1468, 1480, 1494, 1526, 1540, 1570, 1591, 1608, 1618, 1641, 1674, 1699]
```

2026-11-25 938 → 2026-12-24 1,699（+761）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b1b39a38a405` · [字段定义](../../DATASET.md)*
