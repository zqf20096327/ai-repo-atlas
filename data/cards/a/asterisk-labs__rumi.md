# asterisk-labs/rumi

⭐ 62 · C · BSD-3-Clause · 推送 2026-12-22 · [GitHub](https://github.com/asterisk-labs/rumi) · [官网](http://asterisk.coop/rumi/) · 组织维护

**面向 AI4EO 的无状态栅格存储格式与多语言库**

将 Image (B,Y,X) 或 Cube (T,B,Y,X) 栅格切分为独立压缩的 GeoZL 帧，索引存于外部小头文件，读取时仅取所需帧。提供 einops 记法的窗口模式、read_many 并发小批量读取、多线程解码，以及经 CUDA/Metal 的 GPU 直接读取和 DLPack 零拷贝数组。提供 Python/R/Julia/JavaScript 绑定与 C API，可从本地、HTTP、S3 等来源读取。格式在 1.0 前可能变更。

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

- GeoZL 帧独立压缩，按帧读取所需窗口
- CUDA/Metal GPU 直接解码，DLPack 零拷贝给 PyTorch/JAX/TensorFlow/CuPy
- read_many 单次并发读取多文件窗口，用于训练数据加载
- Python/R/Julia/JS 绑定、C API 与浏览器阅读器

## 适用场景

- 为遥感深度学习训练构建数据加载器
- 在 S3/HTTP 等远程存储上按窗口读取 GeoTIFF 类栅格数据
- 在 GPU 上直接解码栅格张量供训练框架使用

## 场景标签

 · 领域:地球观测/数据基础设施

## 证据(README 行号)

> L14: Rumi is stateless raster storage for AI4EO. It cuts an Image or a Cube into
> L21: - **The GDAL raster model, extended with time**, so one file carries an Image `(B, Y, X)`
> L28: - **Minibatches in one call**, with `read_many` fetching windows from many files

## 星数曲线

```mermaid
xychart-beta
    title "asterisk-labs/rumi 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-21", "2026-12-24"]
    y-axis "stars" 9 --> 66
    line [13, 46, 53, 55, 56, 57, 60, 61, 62, 62]
```

2026-11-25 13 → 2026-12-24 62（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `631452610383` · [字段定义](../../DATASET.md)*
