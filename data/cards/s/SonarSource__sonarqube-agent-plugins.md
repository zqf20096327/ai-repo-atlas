# SonarSource/sonarqube-agent-plugins

⭐ 124 · JavaScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/SonarSource/sonarqube-agent-plugins) · 组织维护

**给 AI 编码 agent 接入 SonarQube 代码质量与安全检测的插件集**

由 SonarSource 维护的插件仓库，让 Claude Code、Copilot CLI、Codex、Cursor、Antigravity、Devin、Pi、OpenCode、Kiro、Factory Droid 等 agent 客户端接入 SonarQube：通过 SonarQube CLI 或 MCP Server 检测问题、检查质量门禁/覆盖率/重复度/依赖风险，并为支持的客户端安装 secrets 扫描与 Vortex 分析钩子。前提是拥有 SonarQube Cloud/Server/Community Build 账号并在本机安装 SonarQube CLI；Claude Code 场景需 Node.js 运行 SessionStart 钩子。许可证为 SSAL-1.0。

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

- 支持约 10 种 agent 客户端的一键集成（sonar integrate <agent>）
- 提供 sonar-quality-gate、sonar-fix-issue 等 slash 命令技能
- 在 Claude Code/Copilot CLI/Cursor 附带 sonarqube-reviewer 做 PR/diff 审查
- secrets 扫描与 Vortex 分析钩子可在 agent 循环内运行

## 适用场景

- 让 agent 编码后自动跑质量门禁与密钥泄漏扫描
- 在对话中查看/修复 SonarQube 报出的代码问题
- 接入 CI 之外的 agent 循环做代码安全验证

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L5: SonarQube is the AI code quality and security verification platform used by millions of developers to catch bugs, vu
> L11: The Plugin helps agents connect to SonarQube CLI and SonarQube MCP Server for issue detection, checking project met
> L17: - A SonarQube account (**SonarQube Cloud**, **Server**, or **Community Build**). Some features (for example Vortex 

## 星数曲线

```mermaid
xychart-beta
    title "SonarSource/sonarqube-agent-plugins 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 117 --> 125
    line [118, 119, 120, 121, 122, 123, 124]
```

2026-12-01 118 → 2026-12-30 124（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `814615e7f135` · [字段定义](../../DATASET.md)*
