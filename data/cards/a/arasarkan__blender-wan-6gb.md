# arasarkan/blender-wan-6gb

⭐ 3 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/arasarkan/blender-wan-6gb) · 个人维护

**用 Blender 深度图驱动 Wan 2.1 生成镜头可控视频的工具**

将 Blender 遮挡场景（blockout）的精确深度渲染传入 ComfyUI 中的 Wan 2.1 VACE 1.3B 模型，按提示词生成保留用户几何与相机运动的视频。流程为一条命令：Blender 深度 pass → Wan 生成（16 fps）→ RIFE 插帧到 24 fps；超过 5 秒的片段使用 context windows 节点。setup.bat 自动定位 ComfyUI/Blender、下载约 11 GB 模型文件并校验 SHA256。目标用户是希望在低显存 NVIDIA GPU（6 GB）上做镜头可控视频生成的 Blender 使用者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 深度来自 Blender 几何而非估计器，帧间稳定
- 1.3B 模型可在 6 GB VRAM 的 RTX 4050 笔记本 GPU 上运行
- 超过 5 秒的片段用重叠 81 帧窗口拼接连续镜头
- setup.bat 自动下载模型（SHA256 校验、可断点续传）

## 适用场景

- 按已排好的 Blender 相机动画生成 AI 视频
- 在低显存笔记本 GPU 上做镜头可控的短片生成
- 先用灰色遮挡块快速迭代构图再上色渲染

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: pass from Blender and feeds it to **Wan 2.1 VACE 1.3B** in ComfyUI as a control video. Wan then paints the scene
> L41: |GPU|NVIDIA, 6 GB VRAM (RTX 4050 Laptop)|

## 星数曲线

```mermaid
xychart-beta
    title "arasarkan/blender-wan-6gb 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `129b5669090b` · [字段定义](../../DATASET.md)*
