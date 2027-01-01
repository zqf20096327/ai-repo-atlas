# samugit83/redamon

⭐ 4,029 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/samugit83/redamon) · [官网](https://www.redamon.org) · 组织维护

**自托管 AI 渗透测试平台：图化攻击面、代理利用、PR 修复**

RedAmon 是一个自托管的多用户 AI 渗透测试平台，支持租户隔离、RBAC、ROE 强制与只增审计日志。并行侦察管道将子域名、端口、端点等攻击面合并为 Neo4j 知识图谱；自主代理在 Kali 沙箱内验证 CVE 可利用性并执行利用，每个动作经人工审批门；CypherFix 代理对发现做分诊去重后，由 CodeFix 代理克隆仓库实施修复并开 GitHub PR。Docker 一键部署，需约 7GB 内存起步；支持本地模型使数据不出环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 侦察结果合并为 Neo4j 知识图谱，支持自然语言查询
- Kali 沙箱中自主利用，人工审批门控制
- CodeFix 代理以 11 个代码工具实施修复并开 GitHub PR
- 双向 MCP：接入任意 MCP 服务器作工具，也可从 Claude Code 驱动

## 适用场景

- 对自己拥有授权的基础设施做全流程渗透测试
- 将发现的漏洞自动生成可审查的修复 PR
- 数据不出内网时用本地模型运行评估

## 场景标签

`知识图谱` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L7:  RedAmon is a next-generation, enterprise-grade platform for AI-driven penetration testing, at the forefront of agen
> L64: RedAmon doesn't stop at finding vulnerabilities, it fixes them. The pipeline starts with a 6-phase reconnaissance e

## 星数曲线

```mermaid
xychart-beta
    title "samugit83/redamon 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3521 --> 4075
    line [3567, 3600, 3625, 3639, 3645, 3665, 3688, 3699, 3711, 3719, 3723, 3733, 3739, 3831, 3841, 3850, 3856, 3871, 3909, 3923, 3931, 3939, 3951, 3972, 3999, 4017, 4029]
```

2026-12-03 3,567 → 2027-01-01 4,029（+462）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `2171d2d990bc` · [字段定义](../../DATASET.md)*
