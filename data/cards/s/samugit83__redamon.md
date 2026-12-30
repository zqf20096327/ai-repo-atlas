# samugit83/redamon

⭐ 3,999 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/samugit83/redamon) · [官网](https://www.redamon.org) · 个人维护

**自托管 AI 渗透测试平台：图谱化攻击面并自主利用，修复以 PR 交付**

RedAmon 是自托管、多租户的 AI 驱动渗透测试平台，面向安全团队对其自有基础设施开展授权测试。机制上：并行侦察工具将子域名、端口、端点等攻击面汇入 Neo4j 知识图谱，自主 agent 在 Kali 沙箱内验证 CVE 可利用性与横向移动路径，人工审批门控每一步；CypherFix 对发现做分诊去重后由 CodeFix agent 修复代码并开 GitHub PR。本地模型可在数据不出环境时使用；RBAC、RoE 强制与只追加审计日志由平台提供。部署依赖 Docker，含内存门控检查。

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

- 并行侦察管线将攻击面合并为 Neo4j 知识图谱，支持自然语言查询
- agent 在 Kali 沙箱内自主利用，经人工审批门控推进
- CypherFix 分诊去重发现，CodeFix agent 以 GitHub PR 交付修复
- 支持本地模型，提供 RBAC、RoE 强制与只追加审计日志

## 适用场景

- 对自己拥有或获书面授权的基础设施开展黑盒/白盒渗透评估
- 将侦察发现沉淀为知识图谱并自然语言查询攻击面
- 让修复以可审查的 GitHub PR 形式交付给开发团队
- 数据敏感环境下用本地模型驱动测试流程

## 场景标签

`知识图谱` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L7:  RedAmon is a next-generation, enterprise-grade platform for AI-driven penetration testing, at the forefront of agen
> L64: RedAmon doesn't stop at finding vulnerabilities, it fixes them. The pipeline starts with a 6-phase reconnaissance e
> L98: - Docker Engine 28.0.0 or newer & Docker Compose v2+ (check with `docker version --format '{{.Server.Version}}'`)

## 星数曲线

```mermaid
xychart-beta
    title "samugit83/redamon 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3498 --> 4044
    line [3543, 3554, 3567, 3600, 3625, 3639, 3645, 3665, 3688, 3699, 3711, 3719, 3723, 3733, 3739, 3831, 3841, 3850, 3856, 3871, 3909, 3923, 3931, 3939, 3951, 3972, 3999]
```

2026-12-01 3,543 → 2026-12-30 3,999（+456）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `4152c9c9b8e6` · [字段定义](../../DATASET.md)*
