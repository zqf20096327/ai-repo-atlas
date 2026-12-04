# asterisk-labs/rumi

⭐ 60 · C · BSD-3-Clause · 推送 2026-12-01 · [GitHub](https://github.com/asterisk-labs/rumi) · [官网](http://asterisk.coop/rumi/) · 组织维护

**AI4EO 遥感栅格的无状态存储库：按帧切片读取**

面向 AI 对地观测（AI4EO）场景的栅格存储库：将 Image (B,Y,X) 或 Cube (T,B,Y,X) 切成独立压缩的 GeoZL 帧，索引保存在小型外部头中，读取时只取所需帧。支持 einops 记法描述重排模式、read_many 并发批量读取、多线程解码，以及经 CUDA/Metal 直接写入 GPU 显存，通过 DLPack 向 PyTorch、JAX、CuPy、NumPy、TensorFlow 提供零拷贝数组。提供 Python/R/Julia/JS 绑定与 C API，可从本地、HTTP、S3 等来源读取。格式在 1.0 前可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- GeoZL 帧切片 + 外部头索引，读取只取所需帧
- 经 DLPack 向 PyTorch/JAX/TensorFlow/NumPy 提供零拷贝数组，含 21 种 dtype
- read_many 一次并发读取多文件窗口，适配训练数据加载器
- Linux 经 CUDA、macOS 经 Metal 直接 GPU 读取

## 适用场景

- 为遥感深度学习训练构建按需读取的数据加载器
- 在云存储（S3/GCS/Azure/Hugging Face）上存取 GeoTIFF 类栅格数据
- 在 GPU 训练管线中避免 CPU 中转拷贝
- 从 Python/R/Julia/JavaScript 读写同一栅格格式

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: Rumi is stateless raster storage for AI4EO. It cuts an Image or a Cube into
> L24: - **Minibatches in one call**, with `read_many` fetching windows from many files

## 星数曲线

```mermaid
xychart-beta
    title "asterisk-labs/rumi 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 8 --> 64
    line [12, 13, 12, 13, 46, 53, 55, 56, 57, 60]
```

2026-11-01 12 → 2026-12-04 60（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c057bd97c373` · [字段定义](../../DATASET.md)*
