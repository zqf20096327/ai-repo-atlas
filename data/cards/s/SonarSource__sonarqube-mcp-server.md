# SonarSource/sonarqube-mcp-server

⭐ 698 · Java · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/SonarSource/sonarqube-mcp-server) · [官网](https://www.sonarsource.com/products/sonarqube/mcp-server/) · 组织维护

**让 AI agent 接入 SonarQube 获取代码质量与安全结果的 MCP 服务器**

SonarSource 官方的 Model Context Protocol 服务器，将 SonarQube Server 或 Cloud 的代码质量与安全能力接入各类 AI agent 客户端，并支持在 agent 上下文中直接分析代码片段。README 提供 VS Code、Zed 等一键安装入口，并逐一给出 Antigravity、Claude Code、Codex CLI、Cursor、Gemini CLI、GitHub Copilot、Kiro、Windsurf 等客户端的手动配置方式；运行方式以容器镜像 sonarsource/sonarqube-mcp 为主，需配置 SonarQube token 等环境变量，且支持 SonarQube US/AU 区域端点。README 还包含 token 安全实践与 SonarQube for IDE 集成说明。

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
- 提供交互式配置生成器与多种客户端安装方式
- 支持 SonarQube Cloud US/AU 区域端点配置

## 适用场景

- 在 AI 编码助手中查询代码质量与安全问题
- 在 GitHub Copilot coding agent 的 CI/CD 中接入 SonarQube
- 让 agent 直接分析代码片段的质量
- 在 IDE 中结合 SonarQube for IDE 获取分析结果

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: The SonarQube MCP Server is a Model Context Protocol (MCP) server that enables seamless integration with SonarQube S
> L9: It also supports the analysis of code snippet directly within the agent context.
> L33: If you prefer to configure things yourself, the simplest method is to use our container image at sonarsource/sonarq

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-mcp-server 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-11"]
    y-axis "stars" 685 --> 699
    line [686, 688, 690, 691, 692, 693, 694, 695, 696, 697, 698, 698]
```

2026-11-12 686 → 2026-12-11 698（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `1501aa853b04` · [字段定义](../../DATASET.md)*
