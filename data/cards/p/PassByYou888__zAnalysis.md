# PassByYou888/zAnalysis

⭐ 63 · Pascal · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/PassByYou888/zAnalysis) · [官网](https://zpascal.net/capability/vision-gauge.html) · 个人维护 · 中文 README

**纯 Pascal 数据分析、渲染与统计学习库，服务 Delphi/FPC 开发者**

以纯 Pascal 实现的科学计算库，不依赖第三方 Pascal 库，支持 Delphi 与 FPC（Lazarus）双编译器并跨平台。仓库按五层组织：核心底座（容器、字符串、加密、序列化）、渲染引擎（MemoryRaster 编解码、AGG 移植、2D/3D 绘制与 UI、图表族）、统计学习（线性代数、假设检验、SVM/随机森林等、NLOPT 45 个优化算法）、79 个行业方案单元以及示例工程。README 未见安装命令与依赖说明，主要通过源码与文档使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Pascal 实现，Delphi 与 FPC 双编译器兼容，跨平台可并行
- 完整渲染引擎：PNG/JPEG/WEBP/JPEG-LS/Motion 等编解码、AGG 2.4 移植、2D/3D 图表 85 个系列类
- 统计学习覆盖线性代数、假设检验、SVM、随机森林、DBSCAN 等，NLOPT 含 45 个优化算法
- 60 个计算机视觉单元与 79 个行业解决方案单元

## 适用场景

- 在 Delphi 或 Lazarus 项目中做数据分析与统计建模
- 纯 Pascal 环境下进行图像编解码与计算机视觉处理
- 绘制 2D/3D 图表与仪表板
- 工业场景的统计过程控制与计量

## 场景标签

`数据分析` `图像视频处理` · 领域:效率与自动化

## 证据(README 行号)

> L7: 用纯 Pascal 编写的开源科学计算库：数据分析、渲染引擎与统计学习。不依赖任何第三方 Pascal 库，Delphi 与 FPC（Lazarus）双编译器支持，跨平台、可并行计算。
> L21: `Source/Learn/` 是统计学习与行业解决方案，共 187 个文件（142 个单元、45 个 inc）。`Z.Learn` 系列覆盖线性代数、FFT、统计分布与假设检验、插值拟合、回归、KDTree、KMeans、SVM
> L19: `Source/Render/` 是完整的 Z 轴渲染引擎，顶层 354 个文件（276 个单元、67 个 inc），另有 7 个子目录（5 个平台接口目录、`_test` 与 `知识库`）以及 26 篇中文设计文档。它包含光栅库

## 星数曲线

```mermaid
xychart-beta
    title "PassByYou888/zAnalysis 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-12-21 63 → 2026-12-26 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4a31b31e4edd` · [字段定义](../../DATASET.md)*
