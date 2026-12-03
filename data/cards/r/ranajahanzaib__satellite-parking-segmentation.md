# ranajahanzaib/satellite-parking-segmentation

⭐ 3 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ranajahanzaib/satellite-parking-segmentation) · 个人维护

**停车场分割的可复现遥感基准平台，供研究者评估跨城市泛化**

围绕一个研究问题组织的可复现研究平台：停车场分割模型对训练时未见城市的泛化精度。包含 ParkSeg12k 数据集（RGB/NIR 512×512）的有界本地获取、Next.js 16 前端工作区（数据探查、掩码检查、GeoTIFF 分块推理）、FastAPI 后端（SQLite 任务队列）、PyTorch 多光谱模型（RGB 与 RGB+NIR）与 parkseg CLI。遵循 fail-closed 原则：无验证坐标则阻止地理泛化评估，实验未完成前不展示基准分数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PyTorch 多光谱分割模型（RGB 与 RGB+NIR）带边界感知与 IoU 指标
- 保持 CRS、仿射变换与 nodata 掩码的 GeoTIFF 分块推理
- fail-closed 地理协议：禁止从图像猜测位置，冻结划分与空间泄漏审计
- CLI 提供 doctor 环境诊断、数据校验与 smoke 训练工作流

## 适用场景

- 评估分割模型在从未见过的城市上的泛化表现
- 对大幅 GeoTIFF 卫星影像做保留地理参考的推理
- 复现官方划分并开展带空间泄漏审计的地理实验

## 场景标签

`模型评测` `目标检测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L8: ParkSeg Benchmark is organized around one central research question: **How accurately can a parking lot segmentation
> L41: - **Model Engine**: PyTorch multi-spectral architectures (RGB and RGB+NIR) with boundary-aware and IoU metrics.
> L24: - **Fail-Closed Geography**: Geographic generalization is strictly **blocked** until verified coordinates exist. Lo

## 星数曲线

```mermaid
xychart-beta
    title "ranajahanzaib/satellite-parking-segmentation 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-03"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-03 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4bad4353d513` · [字段定义](../../DATASET.md)*
