# PerryLink/dsh-research-report

⭐ 223 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户提供逐条可离线复核的封存研究报告**

DeepSeek Harness 的社区插件（与官方无关）：把模型给出的每条结论 claim 绑定到内容寻址的不可变证据快照，对数字与引文做字节级核对，生成五类判定（verified/unverified/insufficient/disproven/contradicted），封存为版本化报告目录，封印为 manifest.json 的 SHA-256。附独立 CLI dsh-research-verify 可离线重算封印并逐 claim 复检。刻意不做检索与综合（走 ctx.web/模型），核查是零网络零模型的确定性操作；限制为字节级而非语义级，转述性 claim 判 unverified。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内容寻址证据账本：快照不可变，读取重算哈希，篡改即判 contradicted
- 字节级核查：每个数字与引文须在绑定快照中字面定位，五种判定首中即止
- 版本化封存报告目录，封印为 manifest.json 的 SHA-256，可离线重算复核
- 证伪账本与负知识：被证伪 claim 记入 disconfirmation.jsonl，复报强制置回 disproven

## 适用场景

- 给模型主题与来源后，产出每条结论可被他人离线复核的研究报告
- 审计已封存报告目录：重算封印哈希并逐 claim 复检证据
- 追踪 claim 与证据的绑定关系及历次核查结论（research_trail/ledger_query）
- 拦截报告中未核实、证据不足或与证据矛盾的结论并醒目标注

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的可核查研究报告引擎：claim 绑定不可变证据快照，数字与引文按字节核对，结果封存为版本化报告目录，封印就是、`manifest.json` 的 SHA-256。
> L40: 给模型一个主题和一组来源，`dsh-research-report` 把每条结论（claim）绑定到不可变的证据快照、逐字节核对数字与引文，再把结果封存成一份可独立复核的版本化报告。报告目录里有 `report.md`、`mani
> L100: - **字节级核查**——claim 文本中的每个数字与引文子串都必须能在其绑定快照中字面定位。无绑定证据或无核查字面量 → `unverified`；证据存在但不足以证实或证伪声称字面量 → `insufficient`；标签

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07"]
    y-axis "stars" 211 --> 224
    line [213, 212, 213, 214, 215, 214, 218, 219, 220, 221, 222, 223, 223]
```

2026-11-07 213 → 2026-12-07 223（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `20c9306cccd6` · [字段定义](../../DATASET.md)*
