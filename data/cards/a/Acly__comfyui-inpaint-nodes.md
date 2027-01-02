# Acly/comfyui-inpaint-nodes

⭐ 1,270 · Python · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/Acly/comfyui-inpaint-nodes) · 个人维护

**为 ComfyUI 提供图像修复/外扩节点的扩展包**

一组 ComfyUI 自定义节点，提供 Fooocus inpaint 模型对 SDXL checkpoint 的模型补丁加载、Krea 2 AnyPaint LoRA 修复、LaMa/MAT 小型修复模型的加载与运行，以及遮罩预处理（Expand/Shrink/Stabilize Mask、Fill Masked、Blur Masked）与后处理（Color Match、Denoise to Compositing Mask）节点。安装方式为 ComfyUI Manager 搜索、放入 custom_nodes 目录或 git clone；telea/navier-stokes 填充模式需额外安装 OpenCV。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fooocus inpaint 模型可应用到 SDXL checkpoints
- 支持 LaMa、MAT 修复模型，适用于 outpainting 与物体移除
- 多种遮罩预处理节点（膨胀/收缩/稳定/填充/模糊）
- Color Match 后处理可校正整图色偏

## 适用场景

- 在 ComfyUI 工作流中对图片指定区域做无缝修复
- 通过预处理与外扩工作流进行 outpainting
- 移除图片中的物体或替换遮罩区域内容

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: Nodes for better inpainting with ComfyUI: Fooocus inpaint model for SDXL, LaMa, MAT,
> L155: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Acly/comfyui-inpaint-nodes 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1255 --> 1270
    line [1256, 1257, 1258, 1259, 1258, 1260, 1261, 1260, 1261, 1262, 1264, 1266, 1267, 1268, 1269, 1269]
```

2026-12-03 1,256 → 2027-01-02 1,269（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `5c48ed504c05` · [字段定义](../../DATASET.md)*
