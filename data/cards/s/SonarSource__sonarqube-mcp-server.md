# SonarSource/sonarqube-mcp-server

⭐ 703 · Java · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/SonarSource/sonarqube-mcp-server) · [官网](https://www.sonarsource.com/products/sonarqube/mcp-server/) · 组织维护

**让 AI agent 接入 SonarQube 代码质量与安全数据的 MCP 服务器**

SonarSource 官方的 Model Context Protocol 服务器，将 AI agent 客户端连接到 SonarQube Server 或 Cloud，供 agent 在上下文中获取代码质量与安全信息，并支持直接分析代码片段。以容器镜像分发（支持版本固定与跟随 SonarQube Server 版本的标签），提供交互式配置生成器，并为 Antigravity、Claude Code、Codex CLI、Cursor、Gemini CLI、GitHub Copilot、Kiro、VS Code、Windsurf、Zed 等客户端给出逐个配置说明；使用需提供 SonarQube 用户令牌，README 强调令牌的安全保管实践。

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

- 官方 MCP 服务器，连接 SonarQube Server 或 Cloud
- 支持在 agent 上下文中直接分析代码片段
- 提供交互式配置生成器与多种 AI 客户端的配置示例
- 容器镜像支持版本固定与 SonarQube Server 对齐标签

## 适用场景

- 在 Cursor、VS Code 等 AI 编程客户端中查询代码质量问题
- 在 GitHub Copilot coding agent 的 CI/CD 流程中接入 SonarQube
- 让 AI agent 基于代码质量与安全数据进行修复建议

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: The SonarQube MCP Server is a Model Context Protocol (MCP) server that enables seamless integration with SonarQube S
> L9: It also supports the analysis of code snippet directly within the agent context.
> L33: If you prefer to configure things yourself, the simplest method is to use our container image at sonarsource/sonarq

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-mcp-server 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 689 --> 704
    line [690, 691, 692, 693, 694, 695, 696, 697, 698, 700, 701, 702, 703]
```

2026-11-19 690 → 2026-12-18 703（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b25149650b6a` · [字段定义](../../DATASET.md)*
