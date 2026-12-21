# aisecnomad/Nexus-ShadowScan

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/aisecnomad/Nexus-ShadowScan) · [官网](https://medium.com/@EmmanuelDahunsi) · 个人维护

**给安全团队发现组织内影子 AI agent 并与已批准清单核对**

一款安全审计 CLI 工具，跨九类表面（代码仓库、身份提供方、LLM 网关日志、低代码平台、SaaS、云账号、终端、网络日志、运行进程）发现 AI agent 使用痕迹。38 个连接器、233 条签名/1133 个信号识别编排器、协议、编码 agent、模型提供方等模式；发现与用户提供的已批准 agent 清单（Agent Capability Card、agents.yaml、CSV、AgentBOM）做核对，输出影子标记、L0-L5 自主性分级与 0-100 风险分。检测知识在 YAML 签名包中，收集与分析 fail-closed（失败记 exit 3 而非输出不完整报告）；LLM 分诊为可选项且仅作建议。支持 8 种输出格式与 CI/CD 集成，不发送遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 38 个连接器覆盖 9 类表面，233 条签名/1133 个信号
- 与已批准 agent 清单核对并输出影子判定与风险评分
- 8 种输出格式，含 SARIF 与 CI/CD 集成
- fail-closed 设计：错误标记扫描不完整而非产出看似干净的报告

## 适用场景

- 排查组织内未经批准的 AI agent 与 MCP 接入
- 将扫描结果与 agent 注册清单做漂移检测
- 在 CI 中门禁检查代码仓库的 AI 集成
- 为审计产出 OWASP ASI/MITRE ATLAS 等框架的控制映射证据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10:  Discover evidence of shadow AI agents across your organization and reconcile it against your inventory of approved
> L127:          ─► classify autonomy ─► score risk ─► (opt-in) LLM triage
> L140: - Only the opt-in LLM triage is advisory: its failures are warnings, and it never

## 星数曲线

```mermaid
xychart-beta
    title "aisecnomad/Nexus-ShadowScan 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-12-21"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-22 17 → 2026-12-21 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2f5427946f5d` · [字段定义](../../DATASET.md)*
