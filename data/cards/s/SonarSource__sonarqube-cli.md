# SonarSource/sonarqube-cli

⭐ 310 · TypeScript · LGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/SonarSource/sonarqube-cli) · [官网](https://cli.sonarqube.com/) · 组织维护

**开发者的 SonarQube 命令行工具，接入 AI 编码代理并扫描密钥**

SonarSource 出品的 SonarQube CLI，将 SonarQube Server/Cloud 的静态分析接入终端与 AI 编码代理工作流：扫描硬编码凭据、在本地获取服务端代码质量问题反馈、生成修复建议（限 SonarQube Cloud），默认输出 JSON 并支持 table/toon/csv 格式。通过 hooks 集成 Claude Code、GitHub Copilot CLI 等代理，在代理处理代码前拦截密钥外发，并提供 MCP server 使代理直接读取 SonarQube 数据。需 SonarQube Cloud 或 Server（v2025.1+）账户方可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- `sonar integrate` 为 Claude Code、GitHub Copilot CLI 等安装 pre-tool-use 密钥扫描 hook
- 提供 MCP server，使 AI 代理可直接访问 SonarQube 数据
- toon 输出格式面向 LLM 解析设计，token 占用更低
- 支持 git pre-commit/pre-push hook 与脚本化质量门禁

## 适用场景

- 在提交前扫描代码中的硬编码密钥，防止发送给 LLM 提供商
- 让 AI 编码代理在本地获取服务端质量与安全问题
- 在 CI 或脚本中用 JSON 输出查询项目问题并生成报告

## 场景标签

 · 领域:开发者工具/代码质量与安全

## 证据(README 行号)

> L8: SonarQube CLI integrates SonarQube Server and SonarQube Cloud into terminal and AI coding-agent workflows.
> L19: - **🔗 Agent Integration** — Seamless hooks for Claude Code, GitHub Copilot CLI, Codex, Grok Build, Antigravity, Ope
> L41: 1. **🤖 Agentic Use** — Built-in support for AI coding agents (Claude Code, GitHub Copilot CLI, Codex, Grok Build, A

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-cli 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18"]
    y-axis "stars" 304 --> 311
    line [305, 306, 308, 309, 310, 310]
```

2026-11-19 305 → 2026-12-18 310（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1c8f178ba0a1` · [字段定义](../../DATASET.md)*
