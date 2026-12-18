# certeu/vigilo

⭐ 119 · Python · EUPL-1.2 · 推送 2026-12-16 · [GitHub](https://github.com/certeu/vigilo) · 组织维护

**面向安全人员的 AI 驱动应用安全评估平台，出具带证据的报告**

由 CERT-EU 构建的多用户 Web 平台（API、worker、UI），对自有应用做 AI 代理安全评估。白盒模式接收仓库（上传或 GitLab），经 Survey/Plan/Investigate/Prove/Review/Patch/Report 七阶段流水线，产出经验证的补丁分支；灰盒模式仅需应用地址与登录方式，由推理代理按 observe→understand→hypothesise→act→analyse→verify 循环自主测试。代理经 append-only findings ledger 协调，方法论以 Markdown playbook 形式加载。报告含证据、严重性依据、修复建议、ModSecurity/nginx/Apache 规则与覆盖盲区。标注为实验性软件，结果需人工复核。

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

- 白盒模式七阶段流水线：每个确认漏洞生成一条经验证的修复分支
- 灰盒模式仅凭地址与测试账号自主评估运行中的应用与网络段
- findings ledger 协调代理；结论须引用真实存在的证据
- 报告附 ModSecurity/nginx/Apache 防御规则与覆盖盲区说明

## 适用场景

- 对自己负责的应用做白盒代码安全审查并获取可合并的补丁
- 没有源码的厂商产品或遗留系统做灰盒安全评估
- 对运维的网络段做主机、服务与 TLS 配置盘点

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **AI-driven security assessment of your own applications, built by security people for
> L14: Vigilo is built by **CERT-EU**. It runs as a multi-user web platform (API, worker and
> L111: (dedicated test accounts, or a session). Autonomous agents then work through it the way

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `daedd0e672aa` · [字段定义](../../DATASET.md)*
