# PerryLink/dsh-research-report

⭐ 223 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**为 DeepSeek Harness 生成可离线复核的密封研究报告**

作为 DeepSeek Harness 的社区插件运行，把模型研究报告的每条 claim 绑定到内容寻址的不可变证据快照（SHA-256），逐字节核对数字与引文，输出版本化密封报告目录；封存前重审计并拦截不一致，配套独立 CLI `dsh-research-verify` 无需插件即可离线复核。核查是确定性的，不做语义理解或向量相似；检索与规划刻意交给宿主 `ctx.web`/`ctx.jobs` 与模型。安装走 dsh plugin 的 npm/git/tarball 三通道。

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

- claim 绑定不可变证据快照，数字与引文逐字节核查，五种判定结论
- 版本化密封报告目录，封印为 manifest.json 的 SHA-256，可离线重算复核
- 独立 CLI dsh-research-verify 零插件依赖，支持 JSON/SARIF 输出与 Ed25519 验签
- 证伪账本与负知识：被证伪 claim 复报会被强制置回 disproven

## 适用场景

- 让 agent 产出的研究报告每条结论都能在本地离线复核
- 审计报告证据是否被篡改或删除
- 追踪 claim 与证据的绑定及历次核查结论

## 场景标签

 · 领域:开发者工具/LLM 插件

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的可核查研究报告引擎：claim 绑定不可变证据快照，数字与引文按字节核对，结果封存为版本化报告目录，封印就是、`manifest.json` 的 SHA-256。
> L31: dsh plugin --profile <name> add dsh-research-report
> L42: 给模型一个主题和一组来源，`dsh-research-report` 把每条结论（claim）绑定到不可变的证据快照、逐字节核对数字与引文，再把结果封存成一份可独立复核的版本化报告。默认情况下，报告目录里除了 `report.md

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-20"]
    y-axis "stars" 218 --> 224
    line [219, 220, 221, 222, 223, 223]
```

2026-11-21 219 → 2026-12-20 223（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `87013de35b42` · [字段定义](../../DATASET.md)*
