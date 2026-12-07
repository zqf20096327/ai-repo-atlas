# midspiral/LemmaScript

⭐ 221 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/midspiral/LemmaScript) · [官网](https://lemmascript.org) · 个人维护

**为 TypeScript 生成可形式化验证代码的开发工具链**

针对 TypeScript 程序的验证工具链：用户在普通 TypeScript 代码中添加 `//@ ` 规格注解（requires/ensures/invariant/decreases 等），工具生成 Dafny 或 Lean 4（Velvet 2）形式的可验证代码并执行检查。Dafny 后端生成 .dfy.gen 与 .dfy 两个文件，要求二者差异只能是新增证明内容；LLM 或人工可补充证明。附带 claimcheck（自然语言契约核对）与 guard（运行时前置条件检查）子包，并提供可复用的 GitHub Actions 工作流用于 CI 验证。当前为 Tech Preview，语义与支持仍在演进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- TypeScript 注解生成 Dafny 或 Lean 4 可验证代码
- 支持 requires/ensures/invariant/decreases 等规格注解
- 提供可复用 GitHub Actions 工作流，生成文件过期即失败
- claimcheck 核对自然语言契约与形式规格的一致性

## 适用场景

- 对 TypeScript 项目中的关键逻辑做形式化验证
- 在 CI 中自动检查证明工件是否过期
- 为生成的 Dafny/Lean 证明补充人工或 LLM 辅助的证明内容

## 场景标签

 · 领域:开发工具/程序验证

## 证据(README 行号)

> L8: A verification toolchain for TypeScript. Write ordinary TypeScript with `//@ ` specification annotations. The toolch
> L14: This is a **Tech Preview**: the core idea is there, but support, semantics, and ergonomics are still evolving.

## 星数曲线

```mermaid
xychart-beta
    title "midspiral/LemmaScript 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 113 --> 230
    line [122, 156, 160, 163, 164, 169, 170, 172, 181, 182, 187, 193, 197, 198, 202, 205, 206, 208, 210, 211, 213, 216, 219, 220, 221]
```

2026-11-07 122 → 2026-12-07 221（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `46c73141eccb` · [字段定义](../../DATASET.md)*
