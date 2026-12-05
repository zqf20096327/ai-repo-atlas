# SonarSource/sonarqube-mcp-server

⭐ 698 · Java · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/SonarSource/sonarqube-mcp-server) · [官网](https://www.sonarsource.com/products/sonarqube/mcp-server/) · 组织维护

**给 AI agent 接入 SonarQube 代码质量与安全数据的 MCP 服务器**

SonarSource 官方的 Model Context Protocol 服务器，让 AI agent 客户端读取 SonarQube Server/Cloud 的代码质量与安全数据，并支持在 agent 上下文中直接分析代码片段。通过 Docker 容器镜像分发，以环境变量（SONARQUBE_TOKEN、SONARQUBE_URL 等）配置，README 提供 Antigravity、Claude Code、Codex CLI、Cursor、Gemini CLI、Copilot、Kiro、VS Code、Windsurf、Zed 等客户端的接入步骤，并可与 SonarQube for IDE 集成。token 属敏感凭据，README 强调避免硬编码与提交到版本控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 官方 MCP 服务器，对接 SonarQube Server 与 SonarQube Cloud
- 支持在 agent 上下文中直接分析代码片段
- 提供交互式配置生成器与多个 agent 客户端的接入指引
- 可与 SonarQube for IDE 集成（SONARQUBE_IDE_PORT 配置）

## 适用场景

- 让 IDE 里的 AI 编码助手查询项目的质量门与安全问题
- 在 GitHub Copilot coding agent 的 CI/CD 流程中调用 SonarQube 工具
- 让 agent 直接分析待提交的代码片段

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: The SonarQube MCP Server is a Model Context Protocol (MCP) server that enables seamless integration with SonarQube S
> L9: It also supports the analysis of code snippet directly within the agent context.
> L33: If you prefer to configure things yourself, the simplest method is to use our container image at sonarsource/sonarq

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-mcp-server 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 669 --> 700
    line [677, 671, 680, 684, 686, 688, 690, 691, 692, 693, 694, 695, 696, 697, 698, 698]
```

2026-11-02 677 → 2026-12-05 698（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `bd8d2c133484` · [字段定义](../../DATASET.md)*
