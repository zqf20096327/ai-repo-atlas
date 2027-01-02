# Tencent-Hunyuan/Hunyuan3D-2.1

⭐ 5,026 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) · [官网](https://3d.hunyuan.tencent.com/) · 组织维护 · 中文 README

**腾讯开源的图像生成 3D 资产模型，产出带 PBR 材质的网格**

Hunyuan3D-2.1 是腾讯混元团队发布的图像到 3D 资产生成系统，包含 Huny3D-Shape-v2-1（3.3B，图像到形状）与 Hunyuan3D-Paint-v2-1（2B，纹理生成）两个模型权重，均开放下载。相比此前 RGB 纹理方案，升级为 PBR 材质管线，模拟金属反射、次表面散射等物理光照。系统首次发布完整模型权重与训练代码，可供微调与下游扩展。提供 Python 推理脚本、Gradio 应用与本地 HTTP API（bearer key 鉴权）；纹理生成需编译 CUDA 自定义光栅化器与 C++ 扩展。单对象仅支持一张参考图作为条件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发布完整模型权重与训练代码，支持社区微调与下游扩展
- PBR 材质管线：金属反射、次表面散射等物理光照模拟
- 提供 Gradio App、本地 HTTP API 与 GLB/OBJ 导出
- 支持低显存模式（--low_vram_mode）

## 适用场景

- 从单张参考图生成可用于渲染的 3D 网格与 PBR 贴图
- 基于开源权重与训练代码微调适配特定品类资产
- 本地部署 API/Gradio 服务批量生成 3D 资产

## 场景标签

`微调` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L23: Tencent Hunyuan3D-2.1 is a scalable 3D asset creation system that advances state-of-the-art 3D generation through t
> L50: It takes 10 GB VRAM for shape generation, 21GB for texture generation and 29GB for shape and texture generation in 
> L105: Follow the API quickstart to create and load `HY3D_API_KEY` and, if the checkout is shared, select a private cache

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/Hunyuan3D-2.1 星数(近 8 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4834 --> 5019
    line [4849, 4872, 4895, 4911, 4932, 4985, 5004, 5004]
```

2026-12-24 4,849 → 2027-01-02 5,004（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d5e06d1858dc` · [字段定义](../../DATASET.md)*
