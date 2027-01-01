# Dicklesworthstone/frankenjax

⭐ 14 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Dicklesworthstone/frankenjax) · 个人维护

**为需要无 Python 自动微分的 Rust 开发者重实现 JAX 变换语义**

以 clean-room 方式用 Rust 重实现 JAX 的 jit/grad/vmap 变换语义，提供 JAXPR 式中间表示、157 个 V1 本地原语的正反向自动微分与符号化 grad_to_jaxpr、变换组合、E-graph 等价饱和优化器，以及用 861 个 JAX oracle fixture 做差分一致性验证的测试装置，并带 Trace Transform Ledger 记录变换证据。README 明确其定位是参考实现：嵌入 Rust 应用、作验证 oracle 或学习用途，非生产训练用的 JAX 替代品。支持 Rust 库、C FFI 与 PyO3 Python 绑定三种接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 157 个 V1 本地原语支持 VJP/JVP 与符号 grad_to_jaxpr 自动微分
- 861 个 JAX oracle fixture 的差分一致性验证装置
- E-graph 等价饱和优化器（30 条 IEEE-754 安全规则 + 61 条 opt-in）
- Rust 库、C FFI、PyO3 Python 绑定三种嵌入方式

## 适用场景

- 在 Rust 项目里做自动微分而不引入 Python 依赖
- 研究 jit/grad/vmap 的组合语义与 IR 设计
- 用 JAX oracle fixture 做数值实现的差分验证
- 教学中演示函数式变换与自动微分原理

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: **The problem:** JAX's transform semantics (`jit`, `grad`, `vmap`) are deeply entangled with Python and XLA. There'
> L19: **The solution:** FrankenJAX extracts and reimplements JAX's transform composition model in Rust with a canonical J
> L49: FrankenJAX is not a replacement for JAX in production ML training. It is a **reference implementation** of JAX's ma

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/frankenjax 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cec99284e744` · [字段定义](../../DATASET.md)*
