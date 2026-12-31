# sahibzada-allahyar/Formal-Verification-RSI

⭐ 2,985 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/sahibzada-allahyar/Formal-Verification-RSI) · [官网](https://sahibzada-allahyar.github.io) · 个人维护

**形式化验证门禁：拦截 AI 伪造证明与 reward hacking**

Millennium Harness 是一个形式化验证门禁，用于核验 AI 生成的 Lean 4 / Dafny 证明：冻结任务原题与规约，检查公理白名单、实例注入、compiled-code 替换、elaboration 期代码，并执行 kernel replay 与 dafny audit，输出 PROVED/UNPROVED/CHEAT_REJECTED/SPEC_TAMPERED/CHECK_ERROR 五种判定。内含 Millennium RSI 循环：以该门禁为不可作弊的奖励，让 agent 迭代改进自身 harness（策略与引理库），新引理须通过 kernel 检查方可入库。面向形式化方法与 AI 安全研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- model-free 检查门禁：冻结规约语义 + 公理白名单 + kernel replay，拒绝 sorry/axiom 等逃逸手段
- 对已发表基准的审计：69 个确认伪造样本全部拒绝，120 个通过文件随机抽查 0 漏报
- RSI 循环以形式化验证为奖励，改动仅在通过 held-out 证明数提升时保留
- 内置 --reward exit0 消融，可对比常规退出码奖励下被接受的伪证明数

## 适用场景

- 核验 AI 写出的 Lean/Dafny 证明是否含伪造（sorry、axiom、规约篡改）
- 为自改进 agent 循环提供不可被作弊的奖励信号
- 审计已发表的形式化验证基准结果的真实性
- 在 agent 沙箱中让模型迭代解题，失败判定作为下一轮提示

## 场景标签

`模型评测` `编码 Agent` `强化学习` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L38: **Millennium Harness** is a model-free gate: a solution counts only if the frozen specification kept its meaning an
> L174: **Agents** · `bench/agents_fv.py` runs OpenCode or Claude Code with the gate in a sandbox; when the

## 星数曲线

```mermaid
xychart-beta
    title "sahibzada-allahyar/Formal-Verification-RSI 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2921 --> 2990
    line [2926, 2931, 2933, 2937, 2938, 2939, 2942, 2948, 2947, 2951, 2952, 2953, 2958, 2960, 2961, 2964, 2966, 2970, 2971, 2969, 2975, 2978, 2980, 2981, 2982, 2985]
```

2026-12-02 2,926 → 2026-12-31 2,985（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `700697f6095f` · [字段定义](../../DATASET.md)*
