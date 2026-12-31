# SonarSource/sonarqube-agent-plugins

⭐ 125 · JavaScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/SonarSource/sonarqube-agent-plugins) · 组织维护

**让 AI 编码 agent 接入 SonarQube 代码质量与安全检查的插件集**

SonarSource 官方发布的插件仓库，为 Claude Code、GitHub Copilot CLI、Codex、Antigravity、Devin、Kiro、OpenCode、Pi 等 agent 客户端提供插件包，通过 SonarQube CLI 与 SonarQube MCP Server 实现问题检测、质量门、覆盖率、重复度与依赖风险查询，并在 agent 循环内运行 secrets 扫描（部分客户端支持 Vortex 分析钩子）。前置条件为 SonarQube 账户与本机 SonarQube CLI；各客户端安装方式各异（marketplace/plugin 命令或 git 仓库），许可证为 SSAL-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 9 种 agent 客户端提供各自的插件包与 sonar integrate 接入命令
- 通过 CLI 与 MCP Server 提供问题检测、质量门、覆盖率、依赖风险等技能（slash commands）
- secrets 扫描与 Vortex 分析可在 agent 编辑循环内以钩子方式运行
- 统一入口 /sonarqube:sonar-integrate 引导式配置

## 适用场景

- 在 Claude Code/Codex 等 agent 会话中直接查询 SonarQube 问题与质量门状态
- 让 agent 每次编辑后自动执行代码分析与密钥泄露扫描
- 用自然语言让 agent 检查覆盖率、重复度与依赖风险

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: The Plugin helps agents connect to SonarQube CLI and SonarQube MCP Server for issue detection, checking project met
> L13: How to use: Run `/sonarqube:sonar-integrate` after installation for guided setup: CLI integration and hooks locally

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-agent-plugins 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 117 --> 126
    line [118, 119, 120, 121, 122, 123, 124, 125]
```

2026-12-02 118 → 2026-12-31 125（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e2897af01ff0` · [字段定义](../../DATASET.md)*
