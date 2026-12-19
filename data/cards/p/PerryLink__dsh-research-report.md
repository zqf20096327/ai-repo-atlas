# PerryLink/dsh-research-report

⭐ 223 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**为 DeepSeek Harness 生成可离线复核的密封研究报告**

面向 DeepSeek Harness 的社区插件：把模型产出的每条 claim 绑定到内容寻址的不可变证据快照，对数字与引文做字节级核对，封存为版本化、自包含的报告目录（manifest.json SHA-256 封印），附独立 CLI `dsh-research-verify` 供任何人离线重算复核。刻意不做检索与综合（交给 ctx.web 与模型），只做证据账本、核查与封存；支持可选 Ed25519 签名与非权威的 advisory 模型复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- claim 绑定不可变证据快照，字节级核对数字与引文（verified/unverified/disproven 等五种判定）
- 版本化自包含密封报告：manifest.json SHA-256 封印，篡改可被发现
- 独立 CLI dsh-research-verify 无需挂载插件即可离线逐 claim 复核
- 证伪账本与负知识：被证伪 claim 复报会被强制置回 disproven

## 适用场景

- 给模型生成的研究报告提供可审计的证据链与封存产物
- 让审稿人或第三方在离线环境逐条复核报告结论
- 对报告中被证伪或矛盾的结论保留可追溯记录

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的可核查研究报告引擎：claim 绑定不可变证据快照，数字与引文按字节核对，结果封存为版本化报告目录，封印就是、`manifest.json` 的 SHA-256。
> L31: dsh plugin --profile <name> add dsh-research-report
> L42: 给模型一个主题和一组来源，`dsh-research-report` 把每条结论（claim）绑定到不可变的证据快照、逐字节核对数字与引文，再把结果封存成一份可独立复核的版本化报告。默认情况下，报告目录里除了 `report.md

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-19"]
    y-axis "stars" 218 --> 224
    line [219, 220, 221, 222, 223, 223]
```

2026-11-20 219 → 2026-12-19 223（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `54fece3abae8` · [字段定义](../../DATASET.md)*
