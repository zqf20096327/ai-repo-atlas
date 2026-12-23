# PerryLink/dsh-research-report

⭐ 223 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**给 DeepSeek Harness 提供可离线复核研究报告的插件**

面向 DeepSeek Harness 的社区插件：为研究报告构建内容寻址证据账本，每条 claim 绑定 SHA-256 证据快照，逐字节定位数字与引文并输出五态判定（verified/unverified/insufficient/disproven/contradicted），封存为含 manifest.json、审计日志与证据原文的版本化目录。接收方可用独立 CLI dsh-research-verify 离线重算复核。核查为纯本地确定性计算，默认零模型调用；提供 4 个工具、1 个服务契约与独立 CLI。声明 Node ^24.22.3 || >=26.13.1，适配 DSH >=0.2.2-0 <0.4.0-0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内容寻址证据账本：每次读取重算 SHA-256，篡改即判 contradicted
- 逐 claim 字节级五态核查，转述无字面量如实判 unverified
- 封存为自包含版本化报告目录，封印为 manifest.json 的 SHA-256
- 独立 CLI dsh-research-verify 支持离线复核与 JSON/SARIF 输出

## 适用场景

- 让 agent 产出的研究报告每条结论可被第三方离线复核
- 对报告中数字与引文做防篡改的审计归档
- 需要合规留痕的自动化调研流程中作为证据账本

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的可核查研究报告引擎：每条 claim 绑定内容寻址的不可变证据快照，数字与引文按字节核对，最终封存为自包含的版本化报告目录，封印即 `manifest.json` 的 SHA-256。
> L74: |挂载组件|4 个工具（`evidence_add`、`research_report`、`ledger_query`、`research_trail`）、`ctx.researchReport` 服务、`dsh-research
> L203: |Harness|DeepSeek Harness `>=0.2.2-0 <0.4.0-0`（最近核验 `dsh-v0.3.0-rc.4`，2026-12-18）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-23"]
    y-axis "stars" 219 --> 224
    line [220, 221, 222, 223, 223]
```

2026-11-24 220 → 2026-12-23 223（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `99f339d8bc6d` · [字段定义](../../DATASET.md)*
