# SonarSource/sonarqube-cli

⭐ 313 · TypeScript · LGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/SonarSource/sonarqube-cli) · [官网](https://cli.sonarqube.com/) · 组织维护

**接入 AI 编码代理的 SonarQube 命令行工具：本地扫描密钥与代码质量问题**

由 SonarSource 维护的 CLI，将 SonarQube Server/Cloud 的静态分析接入终端与 AI 编码代理工作流。功能包括：密钥扫描（发现硬编码凭据时以退出码 51 报告并阻止其发送给 LLM 提供方）、本地变更的服务端问题检测、JSON/table/toon/csv 多格式输出（toon 为面向 LLM 的省 token 编码），以及为 Claude Code、GitHub Copilot CLI 等安装 pre-tool-use hook 与 MCP server。需具备 SonarQube Cloud 账户或自托管 Server（v2025.1+）方可使用；提供 brew/mise/choco/脚本多种安装方式。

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

- 为 8 种 AI 编码代理提供 hook 集成与 MCP server
- 密钥扫描阻止硬编码凭据发送给 LLM 提供方
- 面向 LLM 解析的 toon 输出格式与 JSON 默认输出
- 本地变更即可获得服务端问题检测，无需等待 CI

## 适用场景

- 在提交/推送前通过 git hook 扫描暂存文件中的密钥
- 让 Claude Code 等代理在处理代码前自动执行密钥检查
- 以脚本方式批量查询与导出 SonarQube 项目问题报告

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: SonarQube CLI integrates SonarQube Server and SonarQube Cloud into terminal and AI coding-agent workflows.
> L19: - **🔗 Agent Integration** — Seamless hooks for Claude Code, GitHub Copilot CLI, Codex, Grok Build, Antigravity, Ope
> L48: 2. **🖥️ Interactive CLI** — Start with `sonar init` to set up your repository, then run commands directly in your t

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-cli 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 304 --> 314
    line [305, 306, 308, 309, 310, 311, 312, 313, 313]
```

2026-11-25 305 → 2026-12-24 313（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d605c06dc567` · [字段定义](../../DATASET.md)*
