# gl00mt1t4n/bloodspark

⭐ 63 · Quint · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gl00mt1t4n/bloodspark) · 个人维护

**给 Blood 语言开发者的张量/自动微分/神经网络库**

Blood 语言编写的张量、反向模式自动微分与神经网络库，无 Python/C/外部 BLAS 依赖。核心机制：扁平 StoragePool 竞技场内存（每训练步零堆分配）、strided N-D 张量（f32/f64、广播、零拷贝视图）、预分配 Wengert tape 上的 AVX2 SIMD 内核，权限模型显式声明（随机初始化与 checkpoint 需 Fs/Random 能力）。v0.2 提供 RMSNorm/sdpa/MultiHeadAttention 等 transformer 原语；尚不支持 Conv2d 与 GPU 后端，README 标注为 pre-1.0、勿用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 竞技场内存设计，每训练步零堆分配（@budget(max_heap_allocs: 0)）
- 反向模式自动微分与 AVX2 SIMD GEMM 内核，单 CPU 线程运行
- 提供 ViT-MNIST 与 Tiny Char GPT 端到端可运行示例及 SHA-256 BSPK checkpoint
- 维护 PyTorch Coverage Ledger 逐算子对照状态

## 适用场景

- 在 Blood 项目中训练 MLP 与小规模 transformer 模型
- 在无 Python/C 依赖约束的环境下做张量计算与自动微分
- 在单线程 CPU 上训练并做 bit-exact 的 checkpoint 保存与重载

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **Train neural networks in pure Blood, with zero heap allocations per training step.** BloodSpark is a tensor, autog
> L15: - **Reverse-mode autograd & SIMD:** pre-allocated Wengert tape and gradient store over `std.simd` AVX2 kernels (`6x

## 星数曲线

```mermaid
xychart-beta
    title "gl00mt1t4n/bloodspark 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 66
    line [30, 51, 63, 63]
```

2026-12-30 30 → 2027-01-02 63（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e8d5ff4c34b5` · [字段定义](../../DATASET.md)*
