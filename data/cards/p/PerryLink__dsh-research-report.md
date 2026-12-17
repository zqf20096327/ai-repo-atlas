# PerryLink/dsh-research-report

⭐ 223 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**DeepSeek Harness 的可核查研究报告插件：结论逐条绑定证据可复核**

面向 DeepSeek Harness 的社区插件（与官方无关），把模型产出的研究报告封装为可离线复核的产物：每条 claim 绑定内容寻址（SHA-256）的不可变证据快照，数字与引文做字节级字面核对，输出五种核查结论（verified/unverified/insufficient/disproven/contradicted）；报告目录含 manifest.json 封印、审计日志与证伪账本，可由独立 CLI dsh-research-verify 在无账本环境下重算复核。插件刻意不做检索与综合，复用宿主的 ctx.web/ctx.jobs。需 Node 运行时与 DeepSeek Harness 宿主。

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

- claim 绑定 SHA-256 内容寻址证据快照，读取即重算哈希的防篡改账本
- 字节级字面核查输出五种结论，证伪 claim 记入 disconfirmation/disproofs 账本
- 版本化自包含封存报告目录，manifest SHA-256 作为封印
- 独立 dsh-research-verify CLI 零依赖离线复核，支持 JSON/SARIF 输出与 Ed25519 验签

## 适用场景

- 让 AI agent 产出的研究报告每条结论都可被第三方离线复核
- 审稿或审计场景下核对报告数字与引文是否忠实于来源
- 团队需要留存的、带审计日志与证伪记录的报告归档

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的可核查研究报告引擎：claim 绑定不可变证据快照，数字与引文按字节核对，结果封存为版本化报告目录，封印就是、`manifest.json` 的 SHA-256。
> L34:  社区插件，与 DeepSeek 官方无关。唯一仓库：<https://github.com/PerryLink/dsh-research-report>（Gitee 为镜像）。
> L42: 给模型一个主题和一组来源，`dsh-research-report` 把每条结论（claim）绑定到不可变的证据快照、逐字节核对数字与引文，再把结果封存成一份可独立复核的版本化报告。默认情况下，报告目录里除了 `report.md

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-17"]
    y-axis "stars" 217 --> 224
    line [218, 219, 220, 221, 222, 223, 223]
```

2026-11-18 218 → 2026-12-17 223（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `863ed28600f0` · [字段定义](../../DATASET.md)*
