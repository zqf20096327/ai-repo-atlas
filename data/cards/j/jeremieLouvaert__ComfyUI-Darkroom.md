# jeremieLouvaert/ComfyUI-Darkroom

⭐ 143 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/jeremieLouvaert/ComfyUI-Darkroom) · 个人维护

**ComfyUI 的胶片模拟与调色节点套件，面向摄影师/调色师**

ComfyUI 自定义节点集，提供 59 个节点：161 种胶片模拟（含来自 Capture One 样式的 111 彩色/50 黑白胶片预设）、35 组负片×相纸光谱 LUT、102 个镜头配置文件、参考图驱动的 Color Match、调色示波器与 CMYK 印刷工作流。另有 Camera Raw 工具（白平衡、曝光、降噪等）、Lift/Gamma/Gain 与 Log Wheels 等调色节点、镜头光学模拟。全部本地运行，无外部 API 调用与模型下载。面向在 ComfyUI 中做摄影后期的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 59 个节点覆盖胶片模拟、调色、镜头光学与 CMYK 印刷输出
- 161 种胶片预设，其中 56 种由 Capture One 渲染为 3D LUT
- 基于物理建模的 H&D 曲线、颗粒、halation 与负片-相纸链
- 全部本地运行，无外部 API 与模型下载

## 适用场景

- 在 ComfyUI 工作流中给图像加上胶片质感和调色
- 导出 LUT 或输出杂志级 CMYK 印刷文件
- 用示波器和 Color Match 做参考图对色

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Color grading and film emulation for ComfyUI: 59 nodes, 161 film stocks, 35 spectral neg×print LUTs, 102 lens profil
> L7: The most complete color toolset in the ComfyUI ecosystem: physics-based film emulation, DaVinci Resolve-level color 

## 星数曲线

```mermaid
xychart-beta
    title "jeremieLouvaert/ComfyUI-Darkroom 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-17"]
    y-axis "stars" 134 --> 144
    line [135, 137, 138, 139, 140, 141, 143, 143]
```

2026-11-18 135 → 2026-12-17 143（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `26f472fd4476` · [字段定义](../../DATASET.md)*
