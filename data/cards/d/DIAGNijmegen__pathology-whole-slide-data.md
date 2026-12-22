# DIAGNijmegen/pathology-whole-slide-data

⭐ 121 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/DIAGNijmegen/pathology-whole-slide-data) · [官网](https://diagnijmegen.github.io/pathology-whole-slide-data/) · 组织维护

**病理全切片数据处理库：高效采样 patch 训练深度学习模型**

面向计算病理学的 Python 包，统一处理来自不同厂商扫描仪与标注软件的全切片图像及标注。核心是一个 batch iterator，可从切片中按采样策略（随机、均衡、面积等）高效抽取 patch 与标签，标注以 JSON+Shapely 几何形式内存化而非转 mask，patch 在线生成无需落盘，并通过 Concurrent Buffer 共享内存多 worker 并行加载。配置基于 Dicfg（类似 Hydra），支持自定义代码扩展。处于 major version zero，API 未承诺稳定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多后端支持：asap/openslide/pyvips/tiffslide/cucim 可配置切换
- 在线生成 patch 与标签，避免静态数据集落盘
- 共享内存多 worker 并行批量采样
- 支持 ASAP、QuPath、Virtum、Histomicstk 标注格式

## 适用场景

- 为病理切片分类/分割模型构建训练数据管道
- 统一读取多厂商 WSI 与多软件标注
- 在不重存数据的情况下切换 patch 尺寸与放大倍数

## 场景标签

 · 领域:生物医学/病理图像分析

## 证据(README 行号)

> L16: WholeSlideData aims to provide the tools to work with whole slide images and annotations from different vendors and
> L22: > Extracting patches for whole slide images is slow compared to saving the patches to PNGs or NumPy arrays and load

## 星数曲线

```mermaid
xychart-beta
    title "DIAGNijmegen/pathology-whole-slide-data 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-13", "2026-12-22"]
    y-axis "stars" 118 --> 122
    line [119, 121, 121]
```

2026-10-18 119 → 2026-12-22 121（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8eef40633a79` · [字段定义](../../DATASET.md)*
