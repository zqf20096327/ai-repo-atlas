# akademikecerdasanbuatan/ARTEX-INDONESIA

⭐ 30 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/akademikecerdasanbuatan/ARTEX-INDONESIA) · [官网](http://artex-indonesia.id/) · 组织维护

**印尼金融业 AI 代理辅助渗透测试的编排控制台**

面向印尼金融服务业（银行、保险、资本市场、支付、fintech）的 AI 代理渗透测试编排平台。定位为 control plane：负责范围管控（默认拒绝）、策略门控、人工审批队列、审计链（hash-chain 签名的 audit.jsonl）与编排，本身不含 exploit 代码，能力通过包装 nmap/nuclei 等已授权标准工具的 ToolAdapter 接入。纯 Python 标准库实现（零依赖，可选 pyyaml/cryptography），提供 dry-run 示例、Web 控制台与监管者只读门户；LLM Planner 为可选项，受反注入 guardrail 约束，输出必须经 PolicyEngine 与人工审批。许可为专有，需 AKBI 书面授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- control plane 不含 exploit 代码，人工审批 + 签名 RoE 才可 arm
- GuardedLLMPlanner 反提示注入：非 JSON 输出 fail-closed，越界目标丢弃
- 数字孪生沙箱：高风险动作重写目标至隔离副本并记入审计
- 监管者只读门户可验证 LJK 提交的 audit.jsonl 哈希链与签名

## 适用场景

- 对银行/支付系统做经书面授权的渗透测试编排
- SOC 通过 purple_feed.jsonl/CEF 将模拟动作与告警关联
- 向 OJK/BI/BSSN 提交可验证的审计证据链
- 按子行业配置文件（scope/拒止清单/限速/孪生）快速生成演练

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: yang tegas: **orchestration, not autonomy.**
> L127: **Planner model nyata, tunduk gate.** `artex_id.llm.GuardedLLMPlanner`
> L14: > Ini adalah **control plane** — penegakan scope, gate kebijakan, persetujuan

## 星数曲线

```mermaid
xychart-beta
    title "akademikecerdasanbuatan/ARTEX-INDONESIA 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 8 --> 32
    line [10, 25, 26, 28, 30, 30]
```

2026-12-24 10 → 2027-01-01 30（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `299697fb9c01` · [字段定义](../../DATASET.md)*
