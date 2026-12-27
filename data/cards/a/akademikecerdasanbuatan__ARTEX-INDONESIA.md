# akademikecerdasanbuatan/ARTEX-INDONESIA

⭐ 28 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/akademikecerdasanbuatan/ARTEX-INDONESIA) · [官网](http://artex-indonesia.id/) · 组织维护

**面向印尼金融业的 AI 代理渗透测试编排控制面**

面向印尼受 OJK/BI/BSSN 监管的金融服务业的授权渗透测试平台，定位为控制面（control plane）：负责范围强制（default-deny）、策略门控、人工审批、审计链与编排，本身不含利用代码。结构含 planner、并行 worker、流量捕获、人工审批与可审查控制台；能力通过 ToolAdapter 包装已授权的标准评估工具（如 nmap/nuclei）。默认无第三方依赖（stdlib），可选 pyyaml/cryptography 支持 YAML 配置与审计签名，Fase 3 起可接入 LLM planner 并带反注入 guardrail。许可证为专有，仅限授权测试使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- orchestration not autonomy：ACTIVE_HIGH 动作须人工批准，含 kill switch
- 审计链 hash-chain 与签名，监管方可在线验证 audit.jsonl
- GuardedLLMPlanner 反提示注入：越界提议丢弃、非 JSON 输出 fail-closed
- 高风险动作强制转向隔离数字孪生环境执行

## 适用场景

- 银行/支付机构在授权范围内开展可审计的渗透测试
- SOC 通过 purple-team feed 与 SIEM/SOAR 关联模拟事件
- 监管机构（OJK/BI/BSSN）只读验证被监管机构提交的审计证据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: > Ini adalah **control plane** — penegakan scope, gate kebijakan, persetujuan
> L124: **Planner model nyata, tunduk gate.** `artex_id.llm.GuardedLLMPlanner`

## 星数曲线

```mermaid
xychart-beta
    title "akademikecerdasanbuatan/ARTEX-INDONESIA 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 29
    line [10, 25, 26, 28]
```

2026-12-24 10 → 2026-12-27 28（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `2f213cd8cfe8` · [字段定义](../../DATASET.md)*
