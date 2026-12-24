# rmstools/Multinode-Flux2-Klein-for-ComfyUI

⭐ 6 · JavaScript · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/rmstools/Multinode-Flux2-Klein-for-ComfyUI) · 组织维护

**ComfyUI 单节点工作区：FLUX.2 Klein 图像生成、编辑与合成**

面向 ComfyUI 用户的多模式图像节点：在同一节点内提供文生图、图生图、内绘、外绘、图层合成、绘制、换脸、ControlNet、3D 房间搭建与 SeedVR2 放大共十种模式，模型下载与默认选择由节点内的 Install all 完成，并内置更新管理器、14 种语言界面与提示词卡片。安装依赖 ComfyUI 环境与 NVIDIA GPU；换脸/背景去除用的 RMBG-2.0 权重需手动下载。代码以 GPL-3.0-only 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 ComfyUI 节点提供十种图像生成与编辑模式
- Install all 自动下载模型与 LoRA 并自动选择默认模型
- 内置更新管理器，支持 Portable 与 Git 克隆两种安装的更新
- Compose 模式附带自研 RMSedit 与 RMSharmonize 两个 LoRA

## 适用场景

- 在 ComfyUI 中用掩码做局部重绘与外扩
- 通过图层排布或 3D 房间布景后再生成图像
- 用 ControlNet 姿态或深度参考控制生成结果
- 用 SeedVR2 提升生成图像的分辨率

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Ten modes in one ComfyUI node: paint masks, arrange layers, build a room in 3D, guide a pose and use the result in y
> L38: |**Text to Image**|Create an image from a prompt.|
> L47: |**Upscale**|Increase image resolution with SeedVR2.|

## 星数曲线

```mermaid
xychart-beta
    title "rmstools/Multinode-Flux2-Klein-for-ComfyUI 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-14", "2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-03 3 → 2026-12-24 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ed589ade37ae` · [字段定义](../../DATASET.md)*
