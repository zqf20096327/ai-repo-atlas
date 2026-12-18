# asterisk-labs/rumi

⭐ 61 · C · BSD-3-Clause · 推送 2026-12-14 · [GitHub](https://github.com/asterisk-labs/rumi) · [官网](http://asterisk.coop/rumi/) · 组织维护

**面向 AI4EO 的无状态栅格存储：按需读取帧的 GeoTIFF 替代格式**

Rumi 将 Image 或 Cube 切分为独立压缩的 GeoZL 帧，索引存于轻量外部头部，使每次读取只取所需帧。兼容 GDAL 栅格模型并扩展时间维度，用 einops 记法描述存取模式；提供 Python/R/Julia/JavaScript 绑定与 C API。支持 read_many 并发小批量读取训练数据、多线程解码，以及经 CUDA/Metal 直接写入 GPU 显存并零拷贝对接 PyTorch/JAX/TensorFlow。可从本地磁盘、HTTP、S3 等读取。1.0 前格式可能变动。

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

- 帧级独立压缩+外部索引头部，按需读取
- read_many 一次调用并发读取多文件窗口，用于训练数据加载
- CUDA/Metal 直接 GPU 读取，DLPack 零拷贝对接 NumPy/PyTorch/JAX/TensorFlow
- 提供浏览器读取器与 MapLibre playground，及供编码 agent 安装的技能包

## 适用场景

- 为遥感深度学习训练构建按需取样的数据加载器
- 在云存储（S3/GCS/Azure/Hugging Face）上做局部读取
- 多语言（Python/R/Julia/JS）读取同一栅格格式

## 场景标签

 · 领域:地理空间/遥感数据基础设施

## 证据(README 行号)

> L10: Rumi is stateless raster storage for AI4EO. It cuts an Image or a Cube into
> L24: - **Minibatches in one call**, with `read_many` fetching windows from many files
> L28: - **Direct GPU reads** through CUDA on Linux and Metal on macOS, handed to

## 星数曲线

```mermaid
xychart-beta
    title "asterisk-labs/rumi 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-18"]
    y-axis "stars" 9 --> 65
    line [13, 46, 53, 55, 56, 57, 60, 61, 61]
```

2026-11-19 13 → 2026-12-18 61（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a6aa391e8357` · [字段定义](../../DATASET.md)*
