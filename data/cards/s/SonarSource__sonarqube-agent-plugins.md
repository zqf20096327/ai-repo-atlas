# SonarSource/sonarqube-agent-plugins

⭐ 125 · JavaScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/SonarSource/sonarqube-agent-plugins) · 组织维护

**让 AI 编码代理接入 SonarQube 代码质量与安全检查的插件集**

为多种 AI 编码代理（Claude Code、Copilot CLI、Codex 等）提供 SonarQube 集成插件：通过 SonarQube CLI 与 MCP Server 接入问题检测、质量门、测试覆盖率、依赖风险等检查能力，并为各代理安装 secrets 扫描与 Vortex 分析钩子。每个代理有独立插件包与安装命令，统一以 /sonarqube:sonar-integrate 技能做引导式配置，认证依赖 sonar auth login（凭据存 OS keychain）。需持有 SonarQube Cloud/Server/Community Build 账户并本机安装 SonarQube CLI。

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

- 覆盖 9 种代理的插件包，各带 marketplace/plugin 安装命令
- 通过 SonarQube CLI 与 MCP Server 提供问题检测、质量门、覆盖率、依赖风险查询
- 为支持的代理安装 secrets 扫描钩子， entitled 时启用 Vortex 自动验证
- 统一 slash 技能集：onboard/list-issues/fix-issue/quality-gate 等

## 适用场景

- 在 agent 编码循环内自动执行质量门与密钥泄露扫描
- 让代理查询并修复项目中的 SonarQube 问题
- 每次代码编辑后自动触发 Vortex 分析验证

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: SonarQube is the AI code quality and security verification platform used by millions of developers to catch bugs, vu
> L11: The Plugin helps agents connect to SonarQube CLI and SonarQube MCP Server for issue detection, checking project met
> L13: How to use: Run `/sonarqube:sonar-integrate` after installation for guided setup: CLI integration and hooks locally

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-agent-plugins 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 117 --> 126
    line [118, 119, 120, 121, 122, 123, 124, 125, 125]
```

2026-12-03 118 → 2027-01-01 125（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e26a11bae8a8` · [字段定义](../../DATASET.md)*
