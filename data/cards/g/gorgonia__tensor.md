# gorgonia/tensor

⭐ 378 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/gorgonia/tensor) · 组织维护

**为 Go 提供面向机器学习的通用 n 维张量运算库**

Go 语言的 n 维数组（张量）库，提供算术、比较与线性代数运算的函数与方法，当前支持 dense 张量（稀疏矩阵文档待补）。主要用途是支撑 Gorgonia 框架所需的运算。API 设计对照 Go slice 语义（Shape/At/Slice/Stack 等），支持任意元素类型的泛型容器，支持 FlatBuffers、Protocol Buffers、gob、NumPy npy 与 CSV 的编解码，并可通过 Engine 接口自定义内存分配。安装用 go get，测试依赖带 numpy 的 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供泛型 n 维数组及算术、比较、线性代数运算
- 支持 FlatBuffers、Protocol Buffers、gob、NumPy npy、CSV 编解码
- 可通过 Engine 接口自定义内存分配
- API 对照 Go slice 语义抽象（Shape/At/Slice/Transpose 等）

## 适用场景

- 在 Go 中做需要多维数组的数值与科学计算
- 为 Gorgonia 图神经网络框架提供底层张量运算
- 在 Go 程序中读写 NumPy npy 或 CSV 数组数据

## 场景标签

 · 领域:机器学习基础库/数值计算

## 证据(README 行号)

> L3: Package `tensor` is a package that provides efficient, generic (by some definitions of generic) n-dimensional arrays
> L5: The main purpose of this package is to support the operations required by Gorgonia.

## 星数曲线

```mermaid
xychart-beta
    title "gorgonia/tensor 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 377 --> 379
    line [378, 378]
```

2026-12-24 378 → 2026-12-26 378（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1bcd3b60674d` · [字段定义](../../DATASET.md)*
