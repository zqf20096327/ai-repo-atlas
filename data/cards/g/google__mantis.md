# google/mantis

⭐ 3,007 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/google/mantis) · [官网](https://cloud.google.com/) · 组织维护

**让 AI agent 自主发现、复现并修补漏洞的安全工具包**

Mantis 由 skills 技能集与 ADK 参考编排器组成：agent 按需加载从威胁建模、代码审查到补丁与报告的技能，构建 tree-sitter 语义索引（20+ 语法），自动生成威胁模型与假设，复现漏洞（静态分析到动态沙箱），并以对抗循环验证补丁，结果存入 knowledge.db 并支持 SARIF 导出与 MCP sidecar 接入。需 Python 3.12-3.14 与 LLM 凭据，在隔离环境运行，所有发现须经人工核验；PR 扫描 Action 未经验证不可用于门禁合并。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- skills 技能集 + ADK 参考编排器 + GitHub Action 三层结构
- tree-sitter 语义索引覆盖后端、移动、智能合约、固件/RTL 等 20+ 语法
- 沙箱复现漏洞并以对抗循环验证补丁有效
- SARIF 2.1.0 导出与 MCP sidecar 供编码 agent 实时调用

## 适用场景

- 在隔离环境中对仓库做多轮深度安全扫描
- 扫描 PR 中引入的潜在漏洞
- 通过 MCP 让编码 agent 在开发中规避历史漏洞模式

## 场景标签

`网络安全` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: Mantis is a set of skills along with an ADK reference harness for building
> L151: - Patch discovered vulnerabilities, using an adversarial loop to verify the

## 星数曲线

```mermaid
xychart-beta
    title "google/mantis 星数(近 24 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2795 --> 3027
    line [2814, 2818, 2825, 2828, 2840, 2849, 2861, 2871, 2916, 2931, 2936, 2943, 2951, 2955, 2970, 2977, 2984, 2992, 2994, 2996, 3000, 3004, 3008, 3007]
```

2026-11-21 2,814 → 2026-12-20 3,007（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `65a3b629f0d7` · [字段定义](../../DATASET.md)*
