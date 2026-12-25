# certeu/vigilo

⭐ 136 · Python · EUPL-1.2 · 推送 2026-12-18 · [GitHub](https://github.com/certeu/vigilo) · 组织维护

**AI 代理对自有应用做安全评估并输出带证据的报告**

CERT-EU 开发的多用户 Web 平台（API、worker、UI），用 AI 代理对自有应用做安全评估：白盒模式接收源码仓库，经 survey、plan、investigate、prove、review、patch、report 七阶段流水线，产出经复验的补丁分支；灰盒模式只需应用地址与登录方式，代理自主探索并验证发现。每条发现附带可复现证据、独立复测、严重性依据与修复建议，并生成 ModSecurity/nginx/Apache 防护规则。代理通过 append-only findings ledger 协调。README 标注为实验性软件，发现须经人工复核。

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

- 白盒模式七阶段流水线，含每个发现一个经复验的补丁分支
- 灰盒模式无需源码，代理按 observe→understand→hypothesise→act→analyse→verify 循环工作
- 每条发现附可复现证据、独立复测与重测流程
- Headless CLI 可无 UI 运行，输出机器可读 result.json

## 适用场景

- 对自己的代码仓库做白盒安全审查并获取可合并的修复补丁
- 无源码的运行中应用做灰盒漏洞评估
- 为防守方生成 WAF、Web 服务器与检测规则
- 通过 Headless 模式将评估集成到其他服务作为扫描引擎

## 场景标签

`网络安全` `编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **AI-driven security assessment of your own applications, built by security people for
> L14: Vigilo is built by **CERT-EU**. It runs as a multi-user web platform (API, worker and
> L17: - **White-box**, when you have the source code: a team of agents reviews it, proves

## 星数曲线

```mermaid
xychart-beta
    title "certeu/vigilo 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 73 --> 141
    line [78, 81, 83, 84, 87, 88, 89, 90, 92, 95, 98, 100, 110, 119, 127, 131, 132, 134, 136, 136]
```

2026-11-26 78 → 2026-12-25 136（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `34dffa276231` · [字段定义](../../DATASET.md)*
