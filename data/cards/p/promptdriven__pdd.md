# promptdriven/pdd

⭐ 1,416 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/promptdriven/pdd) · [官网](https://promptdriven.ai) · 组织维护

**开发者以提示词为源的工作流工具：先验证提示再生成代码**

Prompt Driven Development 提供 pdd-cli，让提示词文件作为源、代码作为生成产物：在 Claude Code、Codex 等 coding agent 内运行，先从提示生成可点击预览（应用/CLI/API），调整提示后再由 agent 生成代码并自动校验其与提示一致，可开启 PR。提供 npm 与 Python（uv/pip）安装途径，npm 需 Node.js 16+；本地使用无需账号，实时预览需在 promptdriven.ai 登录。另含 Autopilot 自动处理 GitHub issues、pdd doctor 排障命令。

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

- 提示词为源、代码为生成产物的工作流
- 编码前从提示生成可交互预览并调整
- 自动校验生成代码与提示一致，可开 PR
- Autopilot 自动处理 GitHub issues；pdd doctor 排障

## 适用场景

- 写代码前先从提示词预览和验证应用行为
- 在 Claude Code/Codex 工作流中以提示驱动开发
- 让工具自动处理仓库中的 GitHub issues

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L8:  PDD runs inside Claude Code, Codex, and Antigravity — program and verify behavior in plain English prompts before g
> L24: - **Prove the real code:** Prompts stay the source of truth, and automated checks verify your code matches the prom
> L42:  Or run in your terminal: <code>npm install -g @promptdriven/pdd &amp;&amp; pdd setup</code> · Python/PyPI: <code>u

## 星数曲线

```mermaid
xychart-beta
    title "promptdriven/pdd 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 887 --> 1464
    line [935, 936, 937, 938, 990, 1030, 1063, 1094, 1118, 1186, 1219, 1259, 1308, 1322, 1336, 1377, 1416, 1416]
```

2026-11-12 935 → 2026-12-11 1,416（+481）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `25a1c81d8e26` · [字段定义](../../DATASET.md)*
