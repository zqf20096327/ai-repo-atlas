# certeu/vigilo

⭐ 95 · Python · EUPL-1.2 · 推送 2026-12-07 · [GitHub](https://github.com/certeu/vigilo) · 组织维护

**面向自有应用的 AI 智能体安全评估平台，出具证据支撑的报告**

由 CERT-EU 构建的多用户 Web 平台（API、worker、UI），用 AI 智能体对自有应用做安全评估并提供证据。两种模式：白盒模式接收源码仓库（上传或 GitLab），经 survey/plan/investigate/prove/review/patch/report 流水线产出经验证的补丁分支；灰盒模式只需应用地址与登录方式，由推理智能体按观察-假设-验证循环自主测试。智能体通过 append-only findings ledger 协调，方法学存于 Markdown playbook，每条发现附带可复现证据、独立复测、严重性依据与修复/重测步骤，并为防御者生成 ModSecurity/nginx/Apache 规则。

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

- 白盒模式产出每个发现对应的经验证修复分支，可推送为 GitLab merge request
- 灰盒模式由推理智能体在授权范围内自主探索，引擎层强制执行 scope 与 IP 策略
- 每条发现附可复现证据、独立复测、分类与重测步骤，报告明确标注覆盖盲区
- 方法学以 12 个 Markdown playbook 形式组织，运行可中断恢复

## 适用场景

- 对自己负责的 Web 应用、API 或网段做安全评估
- 无源码的第三方或遗留系统通过灰盒模式评估
- 为防御方生成 WAF、Web 服务器与检测规则

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **AI-driven security assessment of your own applications, built by security people for
> L14: Vigilo is built by **CERT-EU**. It runs as a multi-user web platform (API, worker and
> L112: Grey-box is not a scanner with a fixed checklist. One reasoning agent works through

## 星数曲线

```mermaid
xychart-beta
    title "certeu/vigilo 星数(近 21 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 10 --> 102
    line [17, 28, 44, 54, 56, 58, 65, 68, 72, 77, 78, 81, 83, 84, 87, 88, 89, 90, 92, 95, 95]
```

2026-11-14 17 → 2026-12-13 95（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `7b4ed8796616` · [字段定义](../../DATASET.md)*
