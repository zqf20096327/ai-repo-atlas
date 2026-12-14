# SonarSource/sonarqube-cli

⭐ 310 · TypeScript · LGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/SonarSource/sonarqube-cli) · [官网](https://cli.sonarqube.com/) · 组织维护

**给开发者与 AI 编码 agent 用的 SonarQube 命令行工具**

将 SonarQube Server/Cloud 的静态分析接入终端工作流的 CLI：提供密钥泄露扫描（发现密钥时以退出码 51 报告）、本地变更的服务端问题检测、JSON/table/csv/toon 多格式输出与脚本化查询。面向使用 SonarQube 的开发者与 AI 编码 agent 用户，通过 `sonar integrate` 为 Claude Code、Copilot CLI 等安装 pre-tool-use 钩子、agentic 分析集成与 MCP server。依赖 SonarQube Cloud 或自托管 Server（v2025.1+）账号认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 密钥扫描并在代码送入 LLM 提供商前拦截硬编码凭据
- 为 Claude Code/Copilot CLI 安装 pre-tool-use 钩子与 MCP server
- JSON 默认输出及面向 LLM 的 token 高效 toon 格式
- Git pre-commit/pre-push 钩子与 CI 非交互模式

## 适用场景

- 提交前在本地扫描代码中的硬编码密钥
- 不等 CI 直接在终端查询项目代码质量问题
- 让 Claude Code 等 agent 在处理代码前自动执行密钥检查
- 在脚本中批量生成跨项目问题报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: SonarQube CLI integrates SonarQube Server and SonarQube Cloud into terminal and AI coding-agent workflows.
> L19: - **🔗 Agent Integration** — Seamless hooks for Claude Code, GitHub Copilot CLI, Codex, Cursor, Antigravity, OpenCod
> L48: 2. **🖥️ Interactive CLI** — Run commands directly in your terminal to scan code, check issues, and manage SonarQube

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-cli 星数(近 7 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14"]
    y-axis "stars" 303 --> 311
    line [304, 305, 306, 308, 309, 310, 310]
```

2026-11-15 304 → 2026-12-14 310（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `673b67215704` · [字段定义](../../DATASET.md)*
