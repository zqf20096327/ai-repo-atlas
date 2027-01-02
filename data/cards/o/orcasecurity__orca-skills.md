# orcasecurity/orca-skills

⭐ 68 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/orcasecurity/orca-skills) · [官网](https://orca.security/) · 组织维护

**云安全分析师：通过 Claude Code/Codex 技能分析 Orca 告警与修复**

Orca Security 官方发布的技能与插件市场，面向使用 Orca 云安全平台的团队。包含两个插件：`orca-skills` 提供 22 个技能，通过 Orca MCP 服务器读取云环境数据，完成告警分诊、修复影响分析、攻击路径优化、合规差距、身份权限审查等分析并给出修复代码；`security-engineer` 是自治代理，直接调用 Orca API 修复代码仓库问题并按修复开 PR，需 Python 3.10+、gh CLI 与 ORCA_API_TOKEN。支持 Claude Code/Codex/Claude Desktop 安装，也可手动克隆。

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

- 22 个云安全技能：告警分诊、影响分析、合规差距、CVE 影响面、身份权限审查等
- security-engineer 自治代理按修复自动开 PR
- 支持 OAuth2 或 API token 两种 MCP 认证方式
- 提供日常运维、事件响应、审计预备等 10 类推荐工作流

## 适用场景

- 对 Orca 平台产生的安全告警做分诊与自动化调查
- 评估修复某项风险会影响哪些告警与生产依赖
- 上线前扫描刚修改的代码是否可发布
- 批量接入 Kubernetes 集群并排查连接器问题

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L21: |`orca-skills`|22 skills for cloud security analysis and guided remediation through the Orca MCP server, plus `orca
> L97: **Next step:** Configure the Orca Security MCP server (see MCP Configuration below).
> L200: Intelligent alert triage that transforms raw Orca alerts into analyst-friendly summaries with behavioral timelines

## 星数曲线

```mermaid
xychart-beta
    title "orcasecurity/orca-skills 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-28", "2027-01-02"]
    y-axis "stars" 61 --> 69
    line [62, 63, 64, 65, 67, 68, 68]
```

2026-12-04 62 → 2027-01-02 68（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `89c77417ae52` · [字段定义](../../DATASET.md)*
