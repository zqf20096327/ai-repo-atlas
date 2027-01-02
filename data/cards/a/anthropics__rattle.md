# anthropics/rattle

⭐ 34,731 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/anthropics/rattle) · 组织维护

**面向开发者的可验证 Rust 类依赖类型编程语言与研究预览**

Rattle 是一种 Rust 风格的依赖类型语言，目标是通过 requires/ensures 契约与证明义务实现程序的端到端形式化验证，覆盖到 x86 可执行字节。仓库包含编译器、AnTT 证明助手与 x86 处理器形式模型三个组件。定位为 research preview，明确声明不接受贡献、未做安全审计、不适合生产或验证不可信代码。当前仅支持 x86-64 Linux 无 glibc 目标，基于 Bazel 的 monorepo 工作流。提供 Agent Skills 格式的技能文件供 AI 模型辅助使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 带 requires/ensures 契约的依赖类型语言，编译器含已验证的自举 O3 后端
- 附 AnTT 证明助手与可执行的 x86/Linux 形式模型（可运行 GCC、Python、Doom 等）
- 提供 Agent Skills 格式技能文件供 AI 模型辅助证明
- 翻译了超过 230,000 条 Lean Mathlib 定理及一篇 GRH 证明

## 适用场景

- 对系统级程序做函数正确性证明与端到端验证
- 在 x86 形式模型上运行并验证真实 Linux 用户态程序
- 让 AI 模型借助技能文件辅助编写机械化证明

## 场景标签

 · 领域:编程语言/形式化验证

## 证据(README 行号)

> L8: Rattle is a Rust-like, dependently-typed language with the following goals:
> L62: - To work with an AI model, give it the two skills. They follow the Agent Skills format, so you can copy them into 
> L69: - AnTT and Rattle both have known holes, and there may be more. Please do not use either for production use cases.

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/rattle 星数(近 13 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 851 --> 37811
    line [3931, 19256, 24908, 29495, 31392, 32325, 32891, 33228, 33487, 33762, 34552, 34731, 34731]
```

2026-12-19 3,931 → 2027-01-02 34,731（+30,800）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `559997c2af86` · [字段定义](../../DATASET.md)*
