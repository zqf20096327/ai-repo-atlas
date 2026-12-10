# SunDoge/dlpark

⭐ 67 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/SunDoge/dlpark) · [官网](https://crates.io/crates/dlpark) · 个人维护

**Rust 开发者的 DLPack 零拷贝张量互操作库**

纯 Rust 实现的 DLPack 张量交换协议库，支持旧版与 versioned ABI、Python Array API 协议及 DLPack 1.3 C Exchange。通过 cargo feature 按需启用集成：pyo3（Python capsule）、ndarray、image、half、candle、cudarc、safetensors，均以零拷贝方式移动数据（candle 导入除外）。提供 Managed::validate 校验导入描述符，demos 目录含 CUDA/Metal/CuPy/Torch/MLX 交换示例。核心库要求 Rust 1.88+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 legacy 与 versioned ABI 及 DLPack 1.3 C Exchange
- pyo3/ndarray/candle/cudarc/safetensors 等 feature 化零拷贝集成
- Managed::validate 校验导入张量的元数据
- 提供 CuPy/Torch/MLX 交换的可运行示例

## 适用场景

- 在 Rust 与 Python（PyTorch/CuPy/MLX）间零拷贝共享张量
- 从 Rust 导出 safetensors 文件与 mmap 视图
- 在 Rust 中读取 CUDA 设备内存切片

## 场景标签

 · 领域:深度学习基础设施/序列化与互操作

## 证据(README 行号)

> L9: A pure Rust implementation of DLPack for
> L10: zero-copy tensor exchange. It supports the legacy and versioned ABIs, Rust
> L11: container adapters, the Python Array API protocol, and DLPack 1.3 C Exchange.

## 星数曲线

```mermaid
xychart-beta
    title "SunDoge/dlpark 星数(近 7 点)"
    x-axis ["2026-11-11", "2026-11-19", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 67, 68, 67, 67]
```

2026-11-11 66 → 2026-12-10 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d92b155469cd` · [字段定义](../../DATASET.md)*
