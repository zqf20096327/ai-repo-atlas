# midspiral/LemmaScript

⭐ 219 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/midspiral/LemmaScript) · [官网](https://lemmascript.org) · 个人维护

**TypeScript 验证工具链：从注释注解生成 Dafny/Lean 可验证代码**

面向 TypeScript 开发者的程序验证工具链（Tech Preview）：在普通 TypeScript 中书写 `//@ ` 规格注解（requires/ensures/invariant/decreases 等），工具链据此生成可验证代码，后端支持 Dafny 或 Lean 4（配合 Velvet 2）。提供 `lsc gen/check/regen` 命令、按文件清单批量校验、可复用 GitHub Actions workflow 做持续验证，并附带 claimcheck（自然语言契约核对）与 guard（运行时前置条件检查）子包。声明为 Tech Preview，语义与易用性仍在演进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 `//@ ` 注解生成 Dafny 或 Lean 4（Velvet 2）可验证代码
- 可复用 GitHub Actions workflow，生成物过期即构建失败
- claimcheck 子包核对自然语言契约与形式化规格的一致性
- guard 子包生成运行时前置条件检查的 sibling 模块

## 适用场景

- 为 TypeScript 库的函数添加前置/后置条件并做形式化验证
- 在 CI 中持续校验证明与生成文件未过期
- 在应用边界对输入做运行时契约检查

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: A verification toolchain for TypeScript. Write ordinary TypeScript with `//@ ` specification annotations. The toolch
> L21: **Prerequisites:** Node.js >= 18. For the Lean backend: elan. For the Dafny backend: Dafny >= 4.x.

## 星数曲线

```mermaid
xychart-beta
    title "midspiral/LemmaScript 星数(近 24 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 113 --> 228
    line [129, 122, 156, 160, 163, 164, 169, 170, 172, 181, 182, 187, 193, 197, 198, 202, 205, 206, 208, 210, 211, 213, 216, 219]
```

2026-11-02 129 → 2026-12-05 219（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `57719d204992` · [字段定义](../../DATASET.md)*
