# dborrull/DBS_SceneProjection

⭐ 16 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/dborrull/DBS_SceneProjection) · 个人维护

**VFX 合成师的 Nuke gizmo：单帧生成相机投影几何设置**

面向 Nuke 合成流程的开源 gizmo（MIT，v0.9.0，需 Nuke 17.1）：从单帧画面与已跟踪相机出发，经 ComfyUI 调用 MoGe 2 生成度量点图/法线/焦距、SAM 3 按标签生成分割掩码，在 Nuke 的 USD 3D 或经典 3D 系统中构建投影相机与几何（地板、墙面、背景板、按 box/cylinder/relief 等拟合的物体），并吸附到跟踪点云；可选 Apple SHARP 高斯泼溅（仅限非商业用途）。支持从 3DEqualizer/PFTrack 等导入的相机、场景尺度求解、滑动量与轮廓检查、多帧补投影，及实验性的 Pixal3D 生成网格。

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

- 单帧输入经 MoGe 2 深度与 SAM 3 掩码生成投影相机与几何
- 几何吸附跟踪点云，实测投影滑动中位数低于 1.2 px（188 帧）
- 支持 text:role 标签系统与 interior/exterior/urban 等预设
- 可选 SHARP 高斯泼溅与 Pixal3D 实验性生成网格

## 适用场景

- 为跟踪好的镜头从单帧搭建投影合成设置
- 投影绘画/补片在手持镜头上保持贴合
- 用高斯泼溅补充背景板区域

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L15: DBS_SceneProjection is a Nuke gizmo: from one frame of a plate, builds a projection camera and geometry (floor, wal
> L26: Standalone: it talks to your ComfyUI directly (MoGe 2 for depth, SAM 3 for masks). It does
> L34: Nuke (DBS_SceneProjection)  frame -> PNG through the Viewer transform

## 星数曲线

```mermaid
xychart-beta
    title "dborrull/DBS_SceneProjection 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-13", "2026-12-31"]
    y-axis "stars" 12 --> 17
    line [13, 15, 16, 16]
```

2026-12-02 13 → 2026-12-31 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `621ea6bbfffc` · [字段定义](../../DATASET.md)*
