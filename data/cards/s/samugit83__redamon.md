# samugit83/redamon

⭐ 3,699 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/samugit83/redamon) · [官网](https://www.redamon.org) · 个人维护

**自托管 AI 渗透测试平台：图化攻击面、代理漏洞利用、自动开修复 PR**

RedAmon 是自托管的多用户 AI 渗透测试平台，提供基于角色的访问控制、交战规则强制与只增审计日志。工作流：并行侦察管线将子域名、端口、端点、参数合并为 Neo4j 知识图谱；自治代理在 Kali 沙箱中验证 CVE 可利用性，操作经人工审批门；CypherFix 分诊并去重发现，CodeFix 代理克隆仓库后打开修复 GitHub PR。支持本地模型，提供 100+ 安全工具与 Metasploit/OpenVAS 集成，通过 Docker 一键部署，启动时校验内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 攻击面映射为 Neo4j 知识图谱，支持自然语言查询
- Kali 沙箱中的自治代理漏洞利用，经人工审批门
- CypherFix AI 分诊 + CodeFix 代理打开修复 PR
- 自托管多租户，支持本地模型与只增审计日志

## 适用场景

- 对自有基础设施执行全范围授权渗透测试
- 将侦察发现合并为结构化攻击面图谱并查询
- 让代理生成漏洞修复 PR 供人工审查合并
- 数据不能离开环境时用本地模型运行评估

## 场景标签

`知识图谱` `网络安全` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  RedAmon is a next-generation, enterprise-grade platform for AI-driven penetration testing, at the forefront of agen
> L64: RedAmon doesn't stop at finding vulnerabilities, it fixes them. The pipeline starts with a 6-phase reconnaissance e

## 星数曲线

```mermaid
xychart-beta
    title "samugit83/redamon 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3363 --> 3729
    line [3393, 3398, 3405, 3419, 3428, 3436, 3450, 3456, 3462, 3467, 3480, 3497, 3507, 3524, 3534, 3543, 3554, 3567, 3600, 3625, 3639, 3645, 3665, 3688, 3699]
```

2026-11-13 3,393 → 2026-12-12 3,699（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `7e0dd3d278d8` · [字段定义](../../DATASET.md)*
