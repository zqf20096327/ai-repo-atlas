# SunDoge/dlpark

⭐ 67 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/SunDoge/dlpark) · [官网](https://crates.io/crates/dlpark) · 个人维护

**Rust 开发者的 DLPack 零拷贝张量互操作库**

DLPack 的纯 Rust 实现，用于张量零拷贝交换。支持 legacy 与 versioned ABI、Rust 容器适配器、Python Array API 协议及 DLPack 1.3 C Exchange。通过 cargo feature 按需启用集成：pyo3、ndarray、candle、cudarc、safetensors、image、half 等。核心库要求 Rust 1.88 及以上，可选集成可能需要更新的编译器；导出描述符的 finish 为 unsafe，导入方需调用 validate() 校验元数据。提供 CUDA、Metal、图像等可运行演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 legacy 与 versioned ABI 及 DLPack 1.3 C Exchange
- 通过 cargo feature 按需启用 pyo3/ndarray/candle/cudarc/safetensors 等集成
- 张量交换全程零拷贝（candle 导入除外）
- 提供 cuda-python、metal-python、image-python 等完整演示项目

## 适用场景

- 在 Rust 与 Python 之间零拷贝共享张量数据
- 将 ndarray 或 candle 张量导出给 PyTorch/CuPy 使用
- 通过 safetensors 文件或 mmap 读写张量

## 场景标签

 · 领域:深度学习基础设施/张量互操作

## 证据(README 行号)

> L9: A pure Rust implementation of DLPack for
> L10: zero-copy tensor exchange. It supports the legacy and versioned ABIs, Rust

## 星数曲线

```mermaid
xychart-beta
    title "SunDoge/dlpark 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2027-01-02"]
    y-axis "stars" 66 --> 69
    line [67, 68, 67, 67]
```

2026-12-03 67 → 2027-01-02 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `08678d6957d8` · [字段定义](../../DATASET.md)*
