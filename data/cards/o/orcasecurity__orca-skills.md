# orcasecurity/orca-skills

⭐ 62 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/orcasecurity/orca-skills) · [官网](https://orca.security/) · 组织维护

**给 Claude Code/Codex 用的 Orca 云安全分析与修复技能包**

由 Orca Security 发布的技能与插件市场，含两个插件：orca-skills 提供 21 个面向云安全分析的技能（告警分诊、修复影响分析、配置溯源、合规差距、身份审查、CVE 影响面等），通过 Orca MCP server 读取环境数据；security-engineer 是自治 agent，直接调用 Orca API 对仓库中的发现项做修复并为每个修复开一个 PR。支持 Claude Code、Claude Desktop 与 Codex CLI 安装，OAuth2 或 token 两种认证方式；orca-code-scanner 例外，本地运行 Orca CLI，无需 MCP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个技能覆盖告警分诊、影响分析、配置溯源、合规、身份与供应链等云安全问题
- security-engineer 自治 agent 自动修复源码发现项并按修复开 PR
- 支持 Claude Code、Claude Desktop、Codex 三种客户端安装
- 修复输出可选 Terraform/CloudFormation/ARM/Bicep/Pulumi/CLI 格式并写入文件

## 适用场景

- 每日对 Orca 告警做分诊并决定是否处理
- 修复前评估一个告警会连带关闭什么、又会破坏什么
- 从审计日志和 IaC 溯源告警的引入者与部署方式
- 为审计准备合规差距清单与暴露面梳理

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L21: |`orca-skills`|21 skills for cloud security analysis and guided remediation through the Orca MCP server, plus `orca
> L121: **Required:** These skills need the Orca Security MCP server to access your environment data.

## 星数曲线

```mermaid
xychart-beta
    title "orcasecurity/orca-skills 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-20", "2026-12-02", "2026-12-07"]
    y-axis "stars" 54 --> 63
    line [55, 56, 58, 59, 60, 62, 62]
```

2026-11-07 55 → 2026-12-07 62（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `a8dd02ee1b31` · [字段定义](../../DATASET.md)*
