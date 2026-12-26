# akademikecerdasanbuatan/ARTEX-INDONESIA

⭐ 26 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/akademikecerdasanbuatan/ARTEX-INDONESIA) · [官网](http://artex-indonesia.id/) · 组织维护

**面向印尼金融业的 AI 渗透测试编排控制面，含人工审批与审计**

定位为 control plane 而非攻击工具：包含 planner、并行 worker、流量捕获、人工审批队列与可审计控制台，明确声明不包含漏洞利用代码，能力通过 ToolAdapter 包装已授权的标准评估工具（如 nmap/nuclei）。Web 应用提供公开站点、面向 LJK/SOC 的 Operator 控制台（资产图、审批队列、purple-team feed）与面向 OJK/BI/BSSN 的只读监管门户（hash-chain 审计验证）。核心零第三方依赖（stdlib），可选 pyyaml/cryptography、LLM planner（anthropic 示例）、RBAC 多用户、数字孪生沙箱与五个子行业合规 profile。许可为专有。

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

- orchestration not autonomy：ACTIVE_HIGH 动作须具名操作员审批，STOP 即 kill switch
- GuardedLLMPlanner 反注入：模型仅能提议非 exploit 工具，越界目标丢弃，非 JSON 输出 fail-closed
- 监管门户验证 LJK 提交的 hash-chain 签名审计文件
- 数字孪生沙箱：高风险动作重定向到隔离副本并记录原/孪生双目标

## 适用场景

- 银行/支付机构在授权范围内编排渗透测试并留存审计证据
- SOC 通过 correlation_id 将模拟动作与 SIEM 告警关联（CEF/HEC 导出）
- 监管方只读核验被监管机构提交的测试审计链
- 按子行业 profile（银行/保险/资本市场/支付/金融科技）套用 scope 与限速配置

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: > Ini adalah **control plane** — penegakan scope, gate kebijakan, persetujuan
> L12: > manusia, audit, bukti, dan orkestrasi. Ia **tidak memuat kode eksploitasi**.
> L124: **Planner model nyata, tunduk gate.** `artex_id.llm.GuardedLLMPlanner`

## 星数曲线

```mermaid
xychart-beta
    title "akademikecerdasanbuatan/ARTEX-INDONESIA 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 27
    line [10, 25, 26]
```

2026-12-24 10 → 2026-12-26 26（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4eaf8c9d3564` · [字段定义](../../DATASET.md)*
