# SonarSource/sonarqube-cli

⭐ 313 · TypeScript · LGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/SonarSource/sonarqube-cli) · [官网](https://cli.sonarqube.com/) · 组织维护

**将 SonarQube 代码分析与密钥扫描接入终端和 AI agent 工作流的 CLI**

SonarSource 官方命令行工具，把 SonarQube Server/Cloud 的静态分析接入终端与 AI 编码 agent 工作流。三类用法：为 Claude Code、Copilot CLI 等安装 pre-tool-use 钩子以在代码发给 LLM 前扫描硬编码密钥并提供 MCP server；终端交互式查询/分析问题；脚本化 JSON 输出用于 CI/自动化。需 SonarQube Cloud 或 Server 实例认证；本地变更分析仅限 SonarQube Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pre-tool-use 钩子防止硬编码密钥发送给 LLM 提供商
- 提供 MCP server 供 Claude Code/Copilot 直接访问 SonarQube 数据
- 面向 LLM 的 token 高效 toon 输出格式
- JSON/table/toon/csv 四种输出，支持 jq 管道脚本化

## 适用场景

- 让 AI 编码助手在处理代码前自动扫描密钥
- 本地改动在 CI 之前获得服务端代码质量检测
- 脚本批量生成多项目问题报告与质量门禁

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: SonarQube CLI integrates SonarQube Server and SonarQube Cloud into terminal and AI coding-agent workflows.
> L19: - **🔗 Agent Integration** — Seamless hooks for Claude Code, GitHub Copilot CLI, Codex, Grok Build, Antigravity, Ope

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-cli 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 304 --> 314
    line [305, 306, 308, 309, 310, 311, 312, 313]
```

2026-11-24 305 → 2026-12-23 313（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `05f7debc3028` · [字段定义](../../DATASET.md)*
