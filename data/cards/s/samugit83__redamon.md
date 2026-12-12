# samugit83/redamon

⭐ 3,711 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/samugit83/redamon) · [官网](https://www.redamon.org) · 个人维护

**自托管 AI 渗透测试平台：映射攻击面并自动利用、开修复 PR**

自托管的多用户/多租户渗透测试平台，带角色访问控制、交战规则执行与追加式审计日志。工作流为：并行侦察工具将子域、端口、端点等攻击面汇入 Neo4j 知识图谱，AI agent 在人工审批门控下从 Kali 沙箱验证 CVE 可利用性，随后 CypherFix 分诊关联发现，CodeFix agent 用 11 个代码工具实施修复并开 GitHub PR。通过 Docker 部署 8 个以上容器，支持本地模型与 400+ 模型接入，声明适用于授权测试场景。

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

- 攻击面以 Neo4j 知识图谱形式呈现，支持自然语言查询
- agent 在人工审批门控下于 Kali 沙箱执行利用
- CypherFix/CodeFix 关联发现、实施修复并开 GitHub PR
- 声明在 XBOW web 安全基准上以全黑盒方式完成 101/104

## 适用场景

- 对自有基础设施运行全范围授权渗透评估
- 把扫描发现转化为可审查的修复 PR
- 在数据不可外传环境下用本地模型执行安全测试

## 场景标签

`网络安全` `知识图谱` `工作流自动化` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `b333d6e3217e` · [字段定义](../../DATASET.md)*
