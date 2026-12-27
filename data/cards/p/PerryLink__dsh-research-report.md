# PerryLink/dsh-research-report

⭐ 224 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**DeepSeek Harness 的可核查研究报告插件：逐条结论绑定可离线复核的证据**

作为 DeepSeek Harness 社区插件运行，向模型挂载 evidence_add、research_report、ledger_query、research_trail 四个工具：把每条结论绑定到 SHA-256 内容寻址的证据快照，逐字节定位数字与引文，输出 verified/unverified/insufficient/disproven/contradicted 五态判定，最终封存为含 report.md、manifest.json 与证据原文的版本化目录，封印为 manifest 的 SHA-256。核查为零模型调用的本地确定性计算；不安装于 DSH 时无法使用，需 Node ^24.22.3 || >=26.13.1。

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

- 内容寻址证据账本：读取时重算哈希，篡改或缺失判 contradicted
- 字节级五态逐 claim 核查，正文显式标注未核实/矛盾/证伪
- 封存前重审计与负知识：证伪 claim 记入专用 JSONL 并强制回置
- 独立 CLI dsh-research-verify 支持离线复核与 Ed25519 签名

## 适用场景

- 让 AI 写研究报告时每条数字和引文都能离线复核
- 对 agent 产出的报告做防篡改的审计存档
- 在内网隔离策略下限制抓取范围后生成报告

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的可核查研究报告引擎：每条 claim 绑定内容寻址的不可变证据快照，数字与引文按字节核对，最终封存为自包含的版本化报告目录，封印即 `manifest.json` 的 SHA-256。
> L72: |挂载组件|4 个工具（`evidence_add`、`research_report`、`ledger_query`、`research_trail`）、`ctx.researchReport` 服务、`dsh-research
> L201: |Harness|DeepSeek Harness `>=0.4.0-alpha.1 <0.5.0-0`（最近核验 `dsh-v0.4.0-alpha.1`，2026-12-24）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-27"]
    y-axis "stars" 221 --> 224
    line [222, 223, 223]
```

2026-11-28 222 → 2026-12-27 223（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4493f9c2496c` · [字段定义](../../DATASET.md)*
