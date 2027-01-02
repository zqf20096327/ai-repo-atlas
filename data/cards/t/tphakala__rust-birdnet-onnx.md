# tphakala/rust-birdnet-onnx

⭐ 12 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/tphakala/rust-birdnet-onnx) · 个人维护

**Rust 库：运行 BirdNET/Perch ONNX 模型做鸟类声音识别**

用 Rust 实现的 ONNX 推理库，覆盖 BirdNET v2.4/v3.0、Perch v2 与 BSG Finland（265 个芬兰物种）模型，自动从张量形状检测模型类型；提供线程安全分类器、Top-K 预测、GPU 批量推理、按位置与日期的物种分布过滤（meta 模型）、BSG 校准后处理，以及在嵌入向量上运行自定义分类头。ONNX Runtime 默认静态链接，CUDA/cuDNN 动态加载；附带的 CLI 工具仅定位为快速测试，非生产分析用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 BirdNET v2.4/v3.0、Perch v2、BSG Finland 四类模型，自动类型检测
- 批量推理与 CUDA/TensorRT 执行提供者，GPU 内存可控
- RangeFilter meta 模型按位置和日期过滤物种预测
- CustomClassifier 可在 BirdNET 嵌入上运行自定义分类头（如 BattyBirdNET）

## 适用场景

- 分析野外录音 WAV 文件识别鸟类物种
- 在 GPU 上批量处理长期野生动物监测音频
- 按经纬度与日期过滤不可能出现的物种
- 在 BirdNET 嵌入上训练并部署区域自定义分类器

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L12: A Rust library for running inference on BirdNET, Perch, and BSG Finland ONNX models with CUDA GPU support.
> L16: - Support for BirdNET v2.4, v3.0, Perch v2, and BSG Finland models

## 星数曲线

```mermaid
xychart-beta
    title "tphakala/rust-birdnet-onnx 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-04 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e0ac4436be18` · [字段定义](../../DATASET.md)*
