# PerryLink/dsh-research-report

⭐ 223 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**给 DeepSeek Harness 插件提供可离线复核的封存研究报告与证据账本**

面向 DeepSeek Harness 的社区插件：把模型产出的研究报告改为可核查交付物。每条 claim 绑定内容寻址的不可变证据快照（SHA-256），对数字与引文做字节级五态判定（verified/unverified/insufficient/disproven/contradicted），封存为含 manifest.json、审计日志与证据原文的版本化目录，封印为 manifest 的 SHA-256。附独立 CLI dsh-research-verify 供拿到报告的任何人在本机离线重算复核；核查为纯本地确定性计算，默认零模型调用。限制：仅做字面定位不做语义等价判断，转述结论判 unverified。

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

- claim 与证据快照的内容寻址绑定，读取时重算哈希、篡改即判 contradicted
- 字节级五态逐条核查，正文显式标注未核实/证据不足/矛盾/证伪
- 封存为自包含版本化报告目录，封印即 manifest.json 的 SHA-256，附 Ed25519 可选签名
- 独立 CLI dsh-research-verify 支持离线逐 claim 复核，核查零网络零模型调用

## 适用场景

- 让 agent 产出的研究报告每条结论可被第三方离线复核
- 需要防篡改证据留痕的行业调研与引文核对
- 对模型输出做封存前重审计，拦截无证据或被证伪的 claim

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的可核查研究报告引擎：每条 claim 绑定内容寻址的不可变证据快照，数字与引文按字节核对，最终封存为自包含的版本化报告目录，封印即 `manifest.json` 的 SHA-256。
> L74: |挂载组件|4 个工具（`evidence_add`、`research_report`、`ledger_query`、`research_trail`）、`ctx.researchReport` 服务、`dsh-research
> L203: |Harness|DeepSeek Harness `>=0.4.0-alpha.1 <0.5.0-0`（最近核验 `dsh-v0.4.0-alpha.1`，2026-12-24）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 221 --> 224
    line [222, 223, 223]
```

2026-11-27 222 → 2026-12-26 223（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f9f59001c9b0` · [字段定义](../../DATASET.md)*
