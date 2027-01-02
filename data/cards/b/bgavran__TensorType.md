# bgavran/TensorType

⭐ 56 · Idris · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/bgavran/TensorType) · [官网](https://tensortype.org) · 个人维护

**为结构化类型安全 AI 提供张量基础设施的 Idris 2 深度学习框架**

用依赖类型语言 Idris 2 实现的深度学习框架，张量建立在容器之上，可直接消费和产出树、交互协议等结构化数据；张量形状、索引与收缩在编译期检查，命名轴作为一等对象并在调用点校验一致性。接口对标 NumPy/PyTorch。主要用途是结构化神经网络架构的快速原型设计（如广义交叉注意力）。安装依赖 Idris 2 与包管理器 pack，支持 REPL 试用与项目依赖两种方式。README 声明处于早期开发阶段，命名轴尚未完全集成、性能不足。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 张量形状、索引与收缩的编译期类型检查
- 原生支持树、交互协议等任意容器上的非矩形张量
- 命名轴一等对象并在调用点校验一致性
- 提供对标 NumPy/PyTorch 的纯函数式接口

## 适用场景

- 快速原型化结构化神经网络架构
- 在编译期捕获张量形状与索引错误
- 在树等非矩形数据结构上直接做广义线性代数运算

## 场景标签

 · 领域:深度学习/开发框架

## 证据(README 行号)

> L9: TensorType is a deep learning framework implemented in the dependently typed programming language Idris 2.
> L18: Its main use today is rapid prototyping of structured neural network architectures.
> L22: > TensorType is in early stages of development; expect breaking changes. Named axes are not yet fully integrated, a

## 星数曲线

```mermaid
xychart-beta
    title "bgavran/TensorType 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 50 --> 57
    line [51, 52, 53, 54, 55, 56, 56]
```

2026-12-06 51 → 2027-01-02 56（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9f8dfb95e6a4` · [字段定义](../../DATASET.md)*
