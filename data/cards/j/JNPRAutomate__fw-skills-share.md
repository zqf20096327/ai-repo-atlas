# JNPRAutomate/fw-skills-share

⭐ 13 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/JNPRAutomate/fw-skills-share) · 组织维护

**为防火墙工程师提供 34 个 agent 技能：解析、审计、转换配置与合规映射**

面向网络与安全工程师的 agent 技能集合，覆盖五个家族：Cisco/Fortinet/Palo Alto/Juniper SRX 四厂商配置解析（统一中间 schema）、SRX 运维手册（NAT、VPN、MNHA 高可用等）、跨厂商审计/转换/diff 工具、七个 NGFW 合规框架映射（PCI DSS、HIPAA、CMMC 等），以及 Security Director On-Prem 与 ClearPass 部署技能。技能遵循 agentskills.io 规范，通过 install.sh 安装到 Claude Code、Codex 或 Hermes。README 声明合规技能仅为审查辅助，非合规审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 个技能分五个家族，统一四厂商配置 schema
- 七个合规框架的配置到控制项映射（声明为审查辅助非审计）
- 安装器校验 CHECKSUMS.sha256 且仅从 release tag 运行
- 26/34 技能通过独立技术审查

## 适用场景

- 让 agent 解析和审计多厂商防火墙配置
- 迁移防火墙配置时做跨厂商转换与语义 diff
- 为合规评估整理防火墙配置的证据映射

## 场景标签

`网络安全` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L10: Agent skills for real firewall work: parsing, auditing, converting, running Juniper SRX, and deploying Security Dir
> L31: **34 skills** across five families, all model-invoked. Call one explicitly with `/srx-nat` (Claude Code, Hermes) or

## 星数曲线

```mermaid
xychart-beta
    title "JNPRAutomate/fw-skills-share 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 14
    line [10, 13, 13]
```

2026-12-09 10 → 2026-12-12 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b32da87c9097` · [字段定义](../../DATASET.md)*
