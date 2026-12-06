# PerryLink/dsh-research-report

⭐ 223 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的可核查研究报告插件：逐 claim 绑定证据**

以 DeepSeek Harness 插件形式提供的研究报告引擎：把每条结论（claim）绑定到内容寻址、不可变的证据快照，对数字与引文做字节级字面核对（verified/unverified/insufficient/disproven/contradicted 五种判定），结果封存为版本化报告目录，封印为 manifest.json 的 SHA-256，可用独立 CLI dsh-research-verify 离线重算复核。检索与抓取复用 harness 的 ctx.web/ctx.jobs，规划与综合留给模型；核查本身零网络、零模型调用。限制为字节级而非语义级核查，转述性 claim 判 unverified。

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

- 内容寻址证据账本：快照不可变，读取时重算哈希，篡改/删除可被发现
- claim 逐条字节级核查：数字与引文须在绑定快照中字面定位，五类判定首中即止
- 封存报告目录带 manifest.json，封印为 SHA-256，独立 CLI 可离线重算复核
- 证伪账本与负知识：被证伪 claim 记入 disconfirmation.jsonl/disproofs.jsonl

## 适用场景

- 让 AI 生成的研究报告每条结论都附带可离线复核的证据
- 审计他人交付的报告目录，验证封印哈希未被篡改
- 需要显式标注未核实/已证伪缺口的研究写作流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的可核查研究报告引擎：claim 绑定不可变证据快照，数字与引文按字节核对，结果封存为版本化报告目录，封印就是、`manifest.json` 的 SHA-256。
> L40: 给模型一个主题和一组来源，`dsh-research-report` 把每条结论（claim）绑定到不可变的证据快照、逐字节核对数字与引文，再把结果封存成一份可独立复核的版本化报告。报告目录里有 `report.md`、`mani
> L110: - **不做深研循环**——检索编排刻意复用官方底座：搜索/抓取走 `ctx.web`，长任务走 `ctx.jobs`。规划与综合交给模型（或上游插件）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06"]
    y-axis "stars" 211 --> 224
    line [213, 212, 213, 214, 215, 214, 218, 219, 220, 221, 222, 223, 223]
```

2026-11-06 213 → 2026-12-06 223（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `47b6029c5e81` · [字段定义](../../DATASET.md)*
