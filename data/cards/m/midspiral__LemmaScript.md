# midspiral/LemmaScript

⭐ 277 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/midspiral/LemmaScript) · [官网](https://lemmascript.org) · 个人维护

**为 TypeScript 提供形式化验证的工具链（技术预览）**

面向 TypeScript 开发者的验证工具链：在普通 TypeScript 代码中编写 //@ 规约注解，工具链据此生成可验证代码，支持 Dafny 与 Lean 4（Velvet 2）两种后端。提供 lsc 命令做代码生成（gen）与验证（check），Dafny 后端生成 .dfy.gen/.dfy 双文件并要求差异为纯新增，便于合并 LLM 或人工的证明补充；附带 claimcheck 自然语言契约核对、guard 运行时前置条件检查子包，以及可复用的 GitHub Actions 验证工作流。当前为技术预览阶段，支持、语义与易用性仍在演进。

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

- 从带 //@ 注解的 TypeScript 生成 Dafny 或 Lean 4 可验证代码
- lsc check 批量验证，支持 per-file 超时与 Dafny 额外参数
- 提供可复用 GitHub Actions workflow，生成文件过期即失败构建
- 子包 claimcheck 核对自然语言契约、guard 生成运行时前置条件检查

## 适用场景

- 给 TypeScript 库的核心逻辑补上前置/后置条件做形式化验证
- 在 CI 中持续验证已标注规约的源码文件列表
- 将 LLM 或人工撰写的 Dafny 证明以增量方式合并进验证流程

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L8: A verification toolchain for TypeScript. Write ordinary TypeScript with `//@ ` specification annotations. The toolch
> L69: The Dafny backend generates two files per TS source: `foo.dfy.gen` (always regeneratable) and `foo.dfy` (source of 
> L14: This is a **Tech Preview**: the core idea is there, but support, semantics, and ergonomics are still evolving.

## 星数曲线

```mermaid
xychart-beta
    title "midspiral/LemmaScript 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 198 --> 284
    line [205, 206, 208, 210, 211, 213, 216, 219, 220, 221, 223, 234, 237, 238, 240, 241, 245, 248, 251, 254, 259, 266, 268, 269, 271, 277]
```

2026-11-27 205 → 2026-12-26 277（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4d7cbb69491c` · [字段定义](../../DATASET.md)*
