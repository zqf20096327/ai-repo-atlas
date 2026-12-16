# SonarSource/sonarqube-mcp-server

⭐ 702 · Java · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/SonarSource/sonarqube-mcp-server) · [官网](https://www.sonarsource.com/products/sonarqube/mcp-server/) · 组织维护

**给 AI agent 接入 SonarQube 代码质量与安全数据的 MCP 服务器**

SonarSource 官方发布的 Model Context Protocol 服务器，将 SonarQube Server 或 Cloud 的代码质量与安全信息接入各类 AI agent 客户端，并支持在 agent 上下文中直接分析代码片段。运行方式为 OCI 容器镜像（sonarsource/sonarqube-mcp），通过环境变量传入 SonarQube token、组织键与 URL；README 给出 Antigravity、Claude Code、Codex CLI、Cursor、Gemini CLI、GitHub Copilot、Kiro、VS Code、Windsurf、Zed 等客户端的逐步配置说明，并提供交互式配置生成器；token 管理章节强调不硬编码、不入版本控制。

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

- 官方 MCP 服务器，连接 SonarQube Server 与 Cloud
- 支持在 agent 上下文中直接分析代码片段
- 提供 10 余个 AI 客户端的逐步安装配置
- 配置生成器一键产出客户端配置

## 适用场景

- 在 AI 编码助手中查询项目的质量门与安全告警
- 让 agent 在对话中分析代码片段的问题
- 在 GitHub Copilot coding agent 的 CI/CD 流程中接入 SonarQube

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: The SonarQube MCP Server is a Model Context Protocol (MCP) server that enables seamless integration with SonarQube S
> L9: It also supports the analysis of code snippet directly within the agent context.
> L33: If you prefer to configure things yourself, the simplest method is to use our container image at sonarsource/sonarq

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-mcp-server 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 687 --> 703
    line [688, 690, 691, 692, 693, 694, 695, 696, 697, 698, 700, 701, 702, 702]
```

2026-11-17 688 → 2026-12-16 702（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `7745a0637867` · [字段定义](../../DATASET.md)*
