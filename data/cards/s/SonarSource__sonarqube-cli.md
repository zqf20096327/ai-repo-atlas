# SonarSource/sonarqube-cli

⭐ 314 · TypeScript · LGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/SonarSource/sonarqube-cli) · [官网](https://cli.sonarqube.com/) · 组织维护

**把 SonarQube 静态分析接入终端与 AI 编码代理的 CLI**

SonarSource 官方命令行工具，将 SonarQube Server/Cloud 的静态分析能力接入终端工作流：扫描代码中的硬编码凭据、本地获取服务端质量问题反馈、以 JSON/table/csv/toon 格式查询项目 issue，并支持 git hooks 与脚本化质量门禁。AI 相关机制包括：为 Claude Code、GitHub Copilot CLI 等九种编码代理安装 pre-tool-use 钩子（拦截密钥外发）、MCP 服务器接入，以及面向 LLM 的 token 紧凑输出格式 toon。需先接入 SonarQube Cloud 或自托管 Server 方可使用。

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

- 为 9 种 AI 编码代理提供一键钩子集成（sonar integrate claude/copilot 等）
- pre-tool-use 钩子扫描密钥，阻止凭据发送到 LLM 提供商
- 安装 MCP 服务器，从代理内直接访问 SonarQube 数据
- 面向 LLM 的 toon 输出格式与 JSON 默认输出，便于脚本化

## 适用场景

- 在提交/推送前自动扫描代码中的硬编码密钥
- 让编码代理在读取代码前先做密钥扫描防护
- 本地快速查看服务端代码质量问题而无需等 CI
- 在脚本与流水线中批量查询项目 issue 生成报告

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: SonarQube CLI integrates SonarQube Server and SonarQube Cloud into terminal and AI coding-agent workflows.
> L14: The SonarQube CLI integrates enterprise-grade static analysis into your development workflow:
> L19: - **🔗 Agent Integration** — Seamless hooks for Claude Code, GitHub Copilot CLI, Codex, Grok Build, Antigravity, Ope

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-cli 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 305 --> 315
    line [306, 308, 309, 310, 311, 312, 313, 314, 314]
```

2026-12-04 306 → 2027-01-02 314（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5586418463a9` · [字段定义](../../DATASET.md)*
