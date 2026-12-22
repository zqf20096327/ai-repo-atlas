# asterisk-labs/rumi

⭐ 62 · C · BSD-3-Clause · 推送 2026-12-21 · [GitHub](https://github.com/asterisk-labs/rumi) · [官网](http://asterisk.coop/rumi/) · 组织维护

**面向 AI4EO 的无状态栅格存储库：按帧压缩与索引读取**

Rumi 是面向 AI for Earth Observation 的栅格存储库（BSD 3-Clause，Python/R/Julia/JavaScript 多语言绑定）：将 Image 或 Cube 切分为独立压缩的 GeoZL 帧，帧索引保存在外部头文件中，读取时只取所需帧。支持 einops 记法指定切分模式、read_many 并发小批量读取、多线程解码，以及经 DLPack 向 NumPy/PyTorch/JAX/TensorFlow 提供零拷贝数组；Linux 经 CUDA、macOS 经 Metal 直接读入 GPU。格式在 1.0 之前可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 帧级独立压缩与外部索引头，按需读取所需帧
- read_many 单次调用并发读取多文件窗口
- 经 DLPack 零拷贝对接 NumPy/PyTorch/JAX/TensorFlow，支持 21 种 dtype
- Linux CUDA / macOS Metal 直接 GPU 读取，另有 C API 与浏览器 reader

## 适用场景

- 为遥感深度学习训练构建数据加载器
- 在云端对象存储（S3/GCS/Azure）上按窗口读取 GeoTIFF 类数据
- 在 Python/R/Julia/JavaScript 中读写带时间维度的栅格数据

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: Rumi is stateless raster storage for AI4EO. It cuts an Image or a Cube into
> L24: - **Minibatches in one call**, with `read_many` fetching windows from many files
> L28: - **Direct GPU reads** through CUDA on Linux and Metal on macOS, handed to

## 星数曲线

```mermaid
xychart-beta
    title "asterisk-labs/rumi 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 9 --> 66
    line [13, 46, 53, 55, 56, 57, 60, 61, 62, 62]
```

2026-11-23 13 → 2026-12-22 62（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `4fa2bf038fd2` · [字段定义](../../DATASET.md)*
