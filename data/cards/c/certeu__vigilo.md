# certeu/vigilo

⭐ 119 · Python · EUPL-1.2 · 推送 2026-12-16 · [GitHub](https://github.com/certeu/vigilo) · 组织维护

**AI agent 对自有应用做安全评估并出证据报告**

CERT-EU 开发的多用户 Web 平台（API、worker、UI），用 AI agent 对自有应用做安全评估：白盒模式审查源码并对运行副本验证发现、生成已验证的修复分支；灰盒模式无需源码，agent 自主探索运行中的应用并用请求/响应证据证明每项发现。报告区分已确认漏洞、配置错误、加固建议与信息项，附修复方法、复测流程及 ModSecurity/nginx/Apache 防御规则。声明为实验性软件，发现需人工复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 白盒/灰盒双模式：源码审查+已验证补丁，或无源码的运行应用自主评估
- 每项发现附可复现证据、独立复验与复测流程
- 灰盒 agent 基于 observe→understand→hypothesise→act→analyse→verify 循环，配合 Markdown 方法论 playbook
- headless CLI 可无 UI 运行并输出机器可读 result.json

## 适用场景

- 上线前对自己团队的 Web 应用和 API 做安全评估
- 对无源码的供应商产品或遗留系统做灰盒测试
- 获取可合并的修复分支和 WAF/服务器防御规则
- 以扫描引擎形式集成到其他服务的安全流程中

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **AI-driven security assessment of your own applications, built by security people for
> L14: Vigilo is built by **CERT-EU**. It runs as a multi-user web platform (API, worker and
> L17: - **White-box**, when you have the source code: a team of agents reviews it, proves
> L19: - **Grey-box**, when you don't: autonomous agents assess your running application. You

## 星数曲线

```mermaid
xychart-beta
    title "certeu/vigilo 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 50 --> 125
    line [56, 58, 65, 68, 72, 77, 78, 81, 83, 84, 87, 88, 89, 90, 92, 95, 98, 100, 110, 119]
```

2026-11-19 56 → 2026-12-18 119（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d5ac3716f19c` · [字段定义](../../DATASET.md)*
