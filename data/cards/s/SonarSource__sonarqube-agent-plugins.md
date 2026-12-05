# SonarSource/sonarqube-agent-plugins

⭐ 119 · JavaScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/SonarSource/sonarqube-agent-plugins) · 组织维护

**让 AI 编码代理接入 SonarQube 代码质量检查的插件集合**

由 SonarSource 维护的 SonarQube agent 插件，帮助 Claude Code、Copilot CLI、Codex、Cursor、Antigravity、Devin、Kiro、OpenCode、Pi 等 AI 编码代理连接 SonarQube CLI 与 MCP Server，执行问题检测、质量门检查、测试覆盖率与重复度查询、依赖风险获取和密钥扫描；部分场景支持 Vortex 分析在每次编辑后自动运行。各 agent 均有对应的插件安装方式与 sonar integrate 命令，需先完成 sonar auth login。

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

- 为 9 种 AI 编码代理提供插件包与 sonar integrate 一键接线
- 通过 MCP Server 与 CLI 提供问题检测、覆盖率、重复度、依赖风险查询
- 提供 /sonarqube:sonar-* 技能集（onboard、fix-issue、quality-gate 等）
- 支持的 agent 上可启用密钥扫描与 Vortex 分析钩子

## 适用场景

- 在 agent 编码循环中自动执行 SonarQube 质量门与密钥扫描
- 用自然语言让代理查询开放问题、覆盖率或修复指定 issue
- 对 PR/diff 做一次性的质量、依赖与重复度综合审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: SonarQube is the AI code quality and security verification platform used by millions of developers to catch bugs, vu
> L11: The Plugin helps agents connect to SonarQube CLI and SonarQube MCP Server for issue detection, checking project met

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-agent-plugins 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 112 --> 120
    line [114, 113, 114, 115, 116, 118, 119, 119]
```

2026-11-02 114 → 2026-12-05 119（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d88927db37b7` · [字段定义](../../DATASET.md)*
