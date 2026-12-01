# samugit83/redamon

⭐ 3,543 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/samugit83/redamon) · [官网](https://www.redamon.org) · 组织维护

**自托管 AI 渗透测试平台：图谱化攻击面、代理式利用、PR 修复**

自托管的多用户/多租户平台，面向企业安全团队在其自有基础设施上执行 AI 驱动的渗透测试：并行侦察工具将子域、端口、端点、参数合并进 Neo4j 知识图谱；自主 agent 在 Kali 沙箱内验证 CVE 可利用性、测试凭据策略、映射横向移动路径，全过程设有人工审批门；CypherFix 对发现做分诊后由 CodeFix agent 克隆代码库实施修复并开 GitHub PR。平台支持 RBAC、RoE 强制与追加式审计日志，本地模型可用。经 Docker 一键部署，含 OpenVAS 可选全栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行侦察管线实时汇入 Neo4j 攻击面知识图谱，可自然语言查询
- Kali 沙箱内自主利用，人工审批门控制，每步工具调用可审计
- CodeFix agent 用 11 个代码感知工具修复漏洞并开 GitHub PR
- RBAC、RoE 强制、追加式审计日志；支持本地模型防止数据外流

## 适用场景

- 对企业自有基础设施执行全范围黑盒/白盒渗透评估
- Web 漏洞扫描后将修复以 PR 形式交给开发团队评审
- 在数据不能离开内网的环境下用本地模型做渗透测试
- 安全团队多成员协作管理测试范围与用户权限

## 场景标签

`知识图谱` `网络安全` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  RedAmon is a next-generation, enterprise-grade platform for AI-driven penetration testing, at the forefront of agen
> L64: RedAmon doesn't stop at finding vulnerabilities, it fixes them. The pipeline starts with a 6-phase reconnaissance e
> L98: - Docker Engine 28.0.0 or newer & Docker Compose v2+ (check with `docker version --format '{{.Server.Version}}'`)

## 星数曲线

```mermaid
xychart-beta
    title "samugit83/redamon 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 3172 --> 3576
    line [3231, 3239, 3247, 3256, 3261, 3205, 3330, 3365, 3372, 3386, 3393, 3398, 3405, 3419, 3428, 3436, 3450, 3456, 3462, 3467, 3480, 3497, 3507, 3524, 3534, 3543, 3543]
```

2026-10-29 3,231 → 2026-12-01 3,543（+312）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `076baf74d698` · [字段定义](../../DATASET.md)*
