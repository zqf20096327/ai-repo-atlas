# samugit83/redamon

⭐ 3,534 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/samugit83/redamon) · [官网](https://www.redamon.org) · 组织维护

**自托管 AI 渗透测试平台：图化攻击面、代理利用、PR 修复**

面向安全团队的自托管多租户平台，把授权范围内的渗透测试流程组织为一条流水线：并行侦察工具将子域、端口、端点、参数汇入 Neo4j 知识图谱；AI 代理在人工审批门控下于 Kali 沙箱中验证 CVE 可利用性；CypherFix 对发现做分诊去重后，由 CodeFix 代理克隆代码库实施修复并提交 GitHub PR。通过 Docker 一键部署，8 个容器起步，含 RBAC、Rules of Engagement 与只增审计日志，可接本地模型。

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

- 并行侦察流水线实时汇入 Neo4j 攻击面知识图，支持自然语言查询
- 自主代理在人工审批门控与 Kali 沙箱中执行利用验证
- CypherFix/CodeFix 代理将发现转化为代码修复并开 GitHub PR
- 双向 MCP：可接入任意 MCP 服务器作为工具，也可被 Claude Code 等驱动

## 适用场景

- 对自己拥有或获书面授权的基础设施做全范围渗透评估
- 把侦察发现去重排序后自动生成修复 PR 供团队评审
- 数据不得外传的场景下用本地模型运行代理流程

## 场景标签

`编码 Agent` `知识图谱` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L7:  RedAmon is a next-generation, enterprise-grade platform for AI-driven penetration testing, at the forefront of agen
> L64: RedAmon doesn't stop at finding vulnerabilities, it fixes them. The pipeline starts with a 6-phase reconnaissance e

## 星数曲线

```mermaid
xychart-beta
    title "samugit83/redamon 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 3173 --> 3566
    line [3219, 3225, 3231, 3239, 3247, 3256, 3261, 3205, 3330, 3365, 3372, 3386, 3393, 3398, 3405, 3419, 3428, 3436, 3450, 3456, 3462, 3467, 3480, 3497, 3507, 3524, 3534]
```

2026-10-27 3,219 → 2026-11-29 3,534（+315）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `db93f4ac0df7` · [字段定义](../../DATASET.md)*
