# PerryLink/dsh-research-report

⭐ 223 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**给 DeepSeek Harness 提供可离线复核的密封研究报告引擎**

以 DSH 插件形式安装的报告引擎：把每条结论（claim）绑定到内容寻址的不可变证据快照，对数字与引文做字节级字面核对（不做语义理解），生成按主题与时间戳版本化的封存报告目录（manifest.json 的 SHA-256 作为封印）。附独立 CLI `dsh-research-verify`，无需挂载插件即可重算封印并逐 claim 复核。刻意不做检索与综合，复用宿主的 `ctx.web`/`ctx.jobs`，提供 Ed25519 签名、证伪账本与结构化 claim 等可选能力。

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

- claim 与不可变证据快照的字节级绑定核查，输出 verified/unverified/insufficient/disproven/contradicted 五种判定
- 封存报告含 SHA-256 封印与文件清单，独立 verifier 二进制可离线复核
- 证伪账本与负知识：被证伪 claim 记入 disconfirmation.jsonl 并阻止复报
- 可选 Ed25519 manifest 签名与 SARIF 格式输出

## 适用场景

- 给 AI 生成的研究报告配上可审计的证据链
- 让收报告的人在本地离线重算封印、逐条复核结论
- 追踪并记录被证据证伪的结论

## 场景标签

`工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的可核查研究报告引擎：claim 绑定不可变证据快照，数字与引文按字节核对，结果封存为版本化报告目录，封印就是、`manifest.json` 的 SHA-256。
> L34:  社区插件，与 DeepSeek 官方无关。唯一仓库：<https://github.com/PerryLink/dsh-research-report>（Gitee 为镜像）。
> L42: 给模型一个主题和一组来源，`dsh-research-report` 把每条结论（claim）绑定到不可变的证据快照、逐字节核对数字与引文，再把结果封存成一份可独立复核的版本化报告。默认情况下，报告目录里除了 `report.md

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-22"]
    y-axis "stars" 219 --> 224
    line [220, 221, 222, 223, 223]
```

2026-11-23 220 → 2026-12-22 223（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `81dcb36af49c` · [字段定义](../../DATASET.md)*
