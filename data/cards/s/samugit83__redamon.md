# samugit83/redamon

⭐ 3,931 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/samugit83/redamon) · [官网](https://www.redamon.org) · 组织维护

**自托管 AI 渗透测试平台：图化攻击面、代理利用、PR 修复**

RedAmon 是面向授权安全测试的自托管平台，支持多用户/多租户、基于角色的访问控制、RoE 强制与只追加审计日志。工作流为：并行侦察工具将攻击面（子域、端口、端点、参数）合并进 Neo4j 知识图谱，AI 代理在 Kali 沙箱内验证 CVE 可利用性并测试横向移动路径，人在审批门控制下执行；随后 CypherFix 代理对发现去重排序，CodeFix 代理克隆仓库并开出 GitHub 修复 PR。支持本地模型部署，通过 Docker Compose 一键部署，含内存门控检查与 OpenVAS 可选全栈。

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

- 并行侦察管道将攻击面实时合并为 Neo4j 知识图谱，可自然语言查询
- AI 代理在 Kali 沙箱内执行利用，全程经人工审批门
- CypherFix/CodeFix 代理对发现分级并开出 GitHub 修复 PR
- 多用户多租户、RBAC、RoE 强制与只追加审计日志；支持本地模型

## 适用场景

- 对自己拥有或书面授权的基础设施运行黑盒/白盒渗透评估
- 将侦察发现整理为可查询的攻击面知识图谱
- 自动生成漏洞修复 PR 供团队评审合并
- 数据不出内网时用本地模型运行安全评估

## 场景标签

`知识图谱` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L7:  RedAmon is a next-generation, enterprise-grade platform for AI-driven penetration testing, at the forefront of agen
> L64: RedAmon doesn't stop at finding vulnerabilities, it fixes them. The pipeline starts with a 6-phase reconnaissance e
> L38: > 🏆 **Flagship result:** RedAmon solves **101 / 104 (97.1%)** of the XBOW web-security benchmark **fully black-box*

## 星数曲线

```mermaid
xychart-beta
    title "samugit83/redamon 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3454 --> 3974
    line [3497, 3507, 3524, 3534, 3543, 3554, 3567, 3600, 3625, 3639, 3645, 3665, 3688, 3699, 3711, 3719, 3723, 3733, 3739, 3831, 3841, 3850, 3856, 3871, 3909, 3923, 3931]
```

2026-11-26 3,497 → 2026-12-25 3,931（+434）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `ebce0de64342` · [字段定义](../../DATASET.md)*
