# maciejtajber/ComfyUI-StudioLight

⭐ 30 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/maciejtajber/ComfyUI-StudioLight) · [官网](https://metamaterial.dev) · 个人维护

**ComfyUI 3D 布光节点：为图像做三点式影棚重打光**

作为 ComfyUI 自定义节点，在 3D 相机空间提供主光、补光、轮廓光三个可调光源，支持球坐标定位、摄影级光效器、2000K–10000K 黑体色温控制与阴影光线步进。工作流程为先做一次场景分析（法线/深度/反照率），之后调光预览无需重跑生成，最后可选 FLUX.1 精修。提供 FLUX.1 与 Krea 2 两套工作流文件；可选扩散精修模型需自行下载，Krea 2 需 ComfyUI ≥ v0.26.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主/补/轮廓三灯的 3D 球坐标布光与 Kelvin 色温控制
- 一次分析、多次调光的解耦流程与实时布光预览探针
- Schema 1 合成契约：叠加影棚光或遮罩替换主体光
- 附带 FLUX.1 与 Krea 2 Turbo/Raw 原生工作流文件

## 适用场景

- 不改脸和构图，只给生成的肖像换布光方案
- 对已有照片或成品渲染图做影棚级补光
- 对比同一张图在不同光位/色温下的效果

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L26: Stop prompt gambling. StudioLight brings real, three-dimensional studio lighting control directly into ComfyUI.
> L30: StudioLight is a multi-engine lighting system for ComfyUI. It ships dedicated native workflows for **FLUX.1 (includ
> L87: 1. **Analyze Once:** StudioLight estimates surface orientation, relative depth, and intrinsic albedo from the sourc

## 星数曲线

```mermaid
xychart-beta
    title "maciejtajber/ComfyUI-StudioLight 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-21", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 32
    line [5, 6, 16, 19, 25, 27, 30, 30]
```

2026-11-08 5 → 2027-01-02 30（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7afdc071346a` · [字段定义](../../DATASET.md)*
