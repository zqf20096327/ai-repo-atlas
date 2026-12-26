# kanglcn/moraine

⭐ 44 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/kanglcn/moraine) · [官网](https://kanglcn.github.io/moraine/) · 个人维护 · 中文 README

**面向 InSAR 研究者的大数据 SAR 形变后处理工具集**

读取 GAMMA、ISCE2 或 GMTSAR 的配准 SAR 影像堆栈，输出形变时间序列：选取 PS/DS 点、EMI 相位连接、Noise2Fringe 深度学习滤波、最小费用流/EMC 相位解缠、大气与潮汐改正、视线位移与速度计算，并可导出 GeoPackage 供 QGIS 使用。以函数集合而非固定流程组织，基于 zarr 分块处理超内存数据，支持 CPU（numba）与 GPU（numba.cuda）。提供 TOML 流水线（可断点重跑）、自文档化 CLI 与交互可视化。处于 alpha 阶段，API 可能随版本变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- PS/DS 选取、EMI 相位连接、EMCF 解缠等 InSAR 技术的函数集合
- Noise2Fringe 及其 Transformer 滤波模型随 PyTorch 运行
- zarr 分块处理超内存数据，numba.cuda 支持单卡或多卡 GPU
- AGENTS.md 指导编码 agent 运行与检查已验证流水线

## 适用场景

- 将 GAMMA/ISCE2/GMTSAR 结果处理为形变时间序列与速度场
- 在笔记本中以交互地图检查时序位移结果
- 让编码 agent 按 AGENTS.md 运行示例流水线并核对结果
- 导出 GeoPackage 在 QGIS 中查看形变点

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L32: moraine takes co-registered SAR images (GAMMA, ISCE2 or GMTSAR results) to deformation time series: it selects pers
> L33: distributed scatterers, links their phases, filters them with deep learning, unwraps them and computes line of sigh
> L42: - 🧠 **Deep learning filters**: Noise2Fringe (`n2f`) for raster interferograms and the Noise2Fringe Transformer

## 星数曲线

```mermaid
xychart-beta
    title "kanglcn/moraine 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-22", "2026-12-26"]
    y-axis "stars" 43 --> 46
    line [44, 45, 44, 44]
```

2026-11-27 44 → 2026-12-26 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `250d18e7fc58` · [字段定义](../../DATASET.md)*
