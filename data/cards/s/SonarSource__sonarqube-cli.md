# SonarSource/sonarqube-cli

⭐ 310 · TypeScript · LGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/SonarSource/sonarqube-cli) · [官网](https://cli.sonarqube.com/) · 组织维护

**面向开发者与 AI 编码代理的 SonarQube 命令行工具**

SonarSource 出品的命令行工具，把 SonarQube Server/Cloud 的静态分析接入终端工作流：扫描代码中的硬编码凭据（发现密钥时以退出码 51 报告）、在本地查看服务端检测的代码质量问题（JSON/table/toon/csv 输出）、分析本地改动。为 Claude Code、GitHub Copilot CLI 等 9 种 AI 编码代理提供钩子集成，安装 pre-tool-use 秘密扫描钩子与 MCP server，并提供面向 LLM 解析的 toon 输出格式。需连接 SonarQube Cloud 或自托管 Server 方可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描代码中的硬编码凭据，防止密钥被发送给 LLM 提供商
- 为 Claude Code、GitHub Copilot CLI 等 9 种 AI 编码代理安装钩子与 MCP server
- JSON 默认输出及面向 LLM 的 toon 格式，可脚本化查询与管理问题
- 支持 pre-commit/pre-push Git 钩子与非交互式 CI 模式

## 适用场景

- 提交代码前在终端扫描硬编码凭据
- 在 AI 编码代理工作流中自动执行秘密扫描
- 用脚本批量拉取各项目的代码质量问题做报告与质量门禁
- 本地快速查看服务端检测出的问题而不等 CI

## 场景标签

 · 领域:开发者工具/代码质量与安全

## 证据(README 行号)

> L8: SonarQube CLI integrates SonarQube Server and SonarQube Cloud into terminal and AI coding-agent workflows.
> L19: - **🔗 Agent Integration** — Seamless hooks for Claude Code, GitHub Copilot CLI, Codex, Grok Build, Antigravity, Ope
> L48: 2. **🖥️ Interactive CLI** — Run commands directly in your terminal to scan code, check issues, and manage SonarQube

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-cli 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-17"]
    y-axis "stars" 304 --> 311
    line [305, 306, 308, 309, 310, 310]
```

2026-11-18 305 → 2026-12-17 310（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e3608f847d27` · [字段定义](../../DATASET.md)*
