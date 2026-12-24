# gorgonia/tensor

⭐ 378 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/gorgonia/tensor) · 组织维护

**Go 语言张量库：为机器学习提供通用 n 维数组运算**

Go 语言的张量包，提供通用 n 维数组数据结构，附带算术、比较和线性代数运算的函数与方法，设计目标是为 Gorgonia 提供所需的张量操作。当前仅支持 Dense 张量（稀疏矩阵支持标注为待完成），泛型性限于基本类型，底层为扁平数组加 *AP 元数据结构，可通过 Engine 自定义内存分配。安装用 go get，测试需要带 numpy 的 Python。许可证为 Apache 2.0 变体，限制非 Significant Contributor 直接商业盈利。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供算术、比较、线性代数运算的张量操作函数与方法
- 与 Go 切片操作对应的 API 抽象（Shape/Slice/At/Stack 等）
- 支持任意基本类型的 Dense 张量与 Engine 自定义内存分配
- 代码大部分由 genlib2 目录下的生成器产出

## 适用场景

- 在 Go 中进行需要多维数组的科学或数值计算
- 为基于 Gorgonia 的机器学习程序提供张量底座
- 需要 3 维以上 float32 数组而 Go 原生切片不便表达的场景

## 场景标签

 · 领域:机器学习/数值计算基础库

## 证据(README 行号)

> L3: Package `tensor` is a package that provides efficient, generic (by some definitions of generic) n-dimensional arrays
> L5: The main purpose of this package is to support the operations required by Gorgonia.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e031ae71f5d2` · [字段定义](../../DATASET.md)*
