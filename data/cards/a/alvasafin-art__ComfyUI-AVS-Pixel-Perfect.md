# alvasafin-art/ComfyUI-AVS-Pixel-Perfect

⭐ 15 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/alvasafin-art/ComfyUI-AVS-Pixel-Perfect) · 个人维护

**ComfyUI 免蒙版像素保真节点：局部编辑时保持原图像素**

由 Prepare 与 Restore 两个节点组成的 ComfyUI 自定义节点包，用于 AI 图像编辑流程中保持背景、纹理与细节稳定。Prepare 在编辑模型前将图像尺寸补齐到 32 的倍数，Restore 在 VAE Decode 后去除补边、用 SIFT 对齐修正偏移、检测编辑区域并在边界外精确复制参考像素，全程无需手绘蒙版。支持 continue_from_last 在上次结果上连续编辑。依赖 OpenCV（需含 cv2.SIFT_create）与 Numba，Restore 在 CPU 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免蒙版自动检测并混合编辑区域，编辑区外像素精确保留
- SIFT 对齐修正位移，估计色调漂移与纹理差异检测编辑区
- continue_from_last 支持多轮连续编辑并逐像素传递先前编辑
- 模型无关：适配返回解码 RGB 图像的图像编辑模型

## 适用场景

- 对图像做局部编辑时保持背景与纹理不变
- 连续多轮编辑后防止背景和细节漂移
- 人像、静物、风景等照片的迭代精修工作流

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: ## How to connect the nodes
> L17: **AVS Pixel Perfect** helps preserve backgrounds and fine details across successive local edits. The two nodes dete
> L25: The pack works with image-editing models that return a decoded RGB image at the prepared dimensions. The restored i

## 星数曲线

```mermaid
xychart-beta
    title "alvasafin-art/ComfyUI-AVS-Pixel-Perfect 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 16
    line [3, 10, 13, 14, 15, 15]
```

2026-12-20 3 → 2026-12-30 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `966f6ed2efdf` · [字段定义](../../DATASET.md)*
