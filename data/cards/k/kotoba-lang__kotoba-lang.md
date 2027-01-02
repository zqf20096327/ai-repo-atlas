# kotoba-lang/kotoba-lang

⭐ 10 · Clojure · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/kotoba-lang/kotoba-lang) · [官网](https://kotoba-lang.org) · 组织维护

**面向 AI agent 的安全优先 Lisp 语言与编译栈**

Kotoba 是一门以 S 表达式为代码形式的 Lisp 机器语言：代码即数据、显式能力授权、默认拒绝、有界执行，编译产物包括 wasm 与受限 web 工件。提供 Amu 编译器与 kotoba CLI（brew 安装），配套 Kototama VM 契约与 AiueOS 方向。加密边界默认要求混合 X25519+ML-KEM-768 与 ML-DSA-65 签名。核心机制是让 AI 生成代码在确定性权限边界内运行；完整机器、集成调试与自举编译器仍在开发中。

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

- 显式能力与默认拒绝的执行边界，成功与拒绝动作可产生 receipts
- 新加密对象强制混合 X25519+ML-KEM-768，发布签名要求 ML-DSA-65
- 编译到 wasm/web 可移植目标，Clojure 与 EDN 兼容表面
- Lean 形式化证明覆盖 SIR 重写的整数溢出性质

## 适用场景

- 让 AI agent 生成的代码在确定性的权限边界内运行
- 为组件分发与发布提供后量子签名与内容寻址的依赖图
- 用带形式化证明的 Lisp 方言做教学或实验性编译器研究

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L83: Kotoba is an intuitive, declarative, security-first language and computing
> L168: AI can produce useful software faster than a human can review every line. The
> L206: **A language AI agents can use, not abuse.** This is an engineering direction,

## 星数曲线

```mermaid
xychart-beta
    title "kotoba-lang/kotoba-lang 星数(近 2 点)"
    x-axis ["2026-12-23", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `62c7029ea973` · [字段定义](../../DATASET.md)*
