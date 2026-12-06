# certeu/vigilo

⭐ 89 · Python · EUPL-1.2 · 推送 2026-12-03 · [GitHub](https://github.com/certeu/vigilo) · 组织维护

**对自有应用做 AI 驱动安全评估的多用户平台**

CERT-EU 开发的安全评估平台，以 API、worker 与 UI 的多用户 Web 平台运行，提供两种模式：白盒模式接收代码仓库（上传或 GitLab），由 agent 团队走 survey→plan→investigate→prove→review→patch→report 流程，产出带证据的发现与经复核的补丁分支；灰盒模式无需源码，仅提供应用地址与测试账号，由自治 agent 探索并验证。每条发现附可复现证据、严重性依据、修复与复测流程，另输出 ModSecurity/nginx/Apache 防御规则。README 标注为实验性软件，容器、云与 AI-agent 评估尚未实现。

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

- 白盒七阶段流水线：survey、plan、investigate、prove、review、patch、report
- 灰盒 agent 循环 observe→understand→hypothesise→act→analyse→verify，每条发现附请求/响应证据
- 以 findings ledger 协调多 agent，方法论以 Markdown playbook（12 个技能）而非硬编码检查存在
- Safe by design：范围在引擎层于线缆处强制、默认非破坏性、运行可恢复

## 适用场景

- 对自有代码仓库做白盒安全评审并获取已验证补丁
- 无源码的应用（供应商产品/遗留系统）做灰盒安全评估
- 对自己运营的网络段做主机与服务清单及 TLS/认证检查
- 为防御方生成 WAF、Web 服务器与检测规则

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: **AI-driven security assessment of your own applications, built by security people for
> L17: - **White-box**, when you have the source code: a team of agents reviews it, proves
> L96: (dedicated test accounts, or a session). Autonomous agents then work through it the way

## 星数曲线

```mermaid
xychart-beta
    title "certeu/vigilo 星数(近 18 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 4 --> 96
    line [11, 17, 28, 44, 54, 56, 58, 65, 68, 72, 77, 78, 81, 83, 84, 87, 88, 89]
```

2026-11-13 11 → 2026-12-06 89（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `1638239cc2eb` · [字段定义](../../DATASET.md)*
