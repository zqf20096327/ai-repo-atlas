# orcasecurity/orca-skills

⭐ 62 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/orcasecurity/orca-skills) · [官网](https://orca.security/) · 组织维护

**为安全团队提供 Orca 云安全平台 MCP 技能与插件的官方市场仓库**

Orca Security 官方维护的插件市场，收录两个插件：orca-skills 提供 20 个面向云安全分析与修复引导的技能，通过 Orca MCP server 读取云环境数据，覆盖告警分诊、影响分析、配置溯源、合规缺口、身份权限、数据暴露等场景；security-engineer 为自治修复代理，读取代码仓库并按每个修复开一个 PR。支持 Claude Code、Claude Desktop、Codex 与手动克隆安装，需配置 Orca MCP server 与 API 认证（OAuth2 或 token）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个云安全分析技能（告警分诊/影响分析/配置溯源/晨报等）
- security-engineer 自治代理按修复逐项开 PR
- 支持 Claude Code / Claude Desktop / Codex 三种客户端安装
- 提供 8 类推荐工作流（日常运维/事件响应/审计前检查等）

## 适用场景

- 每日晨报式查看云安全告警并分诊
- 修复告警前分析对生产环境的连带影响
- 事件响应时溯源告警来源与影响范围
- 写完代码后扫描刚改动的部分是否可上线

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L21: |`orca-skills`|20 skills for cloud security analysis and guided remediation through the Orca MCP server, plus `orca
> L118: **Required:** These skills need the Orca Security MCP server to access your environment data.

## 星数曲线

```mermaid
xychart-beta
    title "orcasecurity/orca-skills 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-20", "2026-12-02", "2026-12-03"]
    y-axis "stars" 54 --> 63
    line [56, 55, 56, 58, 59, 60, 62, 62]
```

2026-10-31 56 → 2026-12-03 62（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5bc6c3ebd7fa` · [字段定义](../../DATASET.md)*
