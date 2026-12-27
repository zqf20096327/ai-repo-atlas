# ketle-man/comfyui-vrm-pose-editor

⭐ 23 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ketle-man/comfyui-vrm-pose-editor) · 个人维护

**ComfyUI 的浏览器端 3D 姿势编辑节点，支持 VRM/GLB/GLTF**

基于 Three.js 与 three-vrm 的 ComfyUI 自定义节点：在浏览器中加载 VRM/GLB/GLTF 模型，通过拖拽骨骼摆姿势，支持关键帧时间轴编排姿势、相机与灯光动画，并将结果以 PNG 输出到工作流。提供灯光编辑器、姿势库、弹簧骨骼物理、风效、LookAt、Shape Keys 滑杆；可经 ComfyUI 原生 SAM 3D Body 节点将图像人物姿势复刻到 VRM，内置 Lip Sync（日/英文本驱动口型）并支持 VOICEVOX 或 Lemonade 生成配音音频。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内拖拽骨骼摆姿势，关键帧时间轴编排姿势/相机/灯光动画
- 加载 VRM/GLB/GLTF，支持 .vrma 动画播放或采样为姿势关键帧
- 弹簧骨骼物理与风效模拟，LookAt 视线追踪
- 文本驱动 Lip Sync，支持 VOICEVOX/Lemonade 语音引擎

## 适用场景

- 为图像生成工作流摆出精确的 3D 人物姿势并输出参考图
- 制作 VRM 角色的姿势与相机动画并导出 WebM/MP4/GIF
- 给 VRM 模型添加口型同步与自动眨眼

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: An interactive 3D pose editor node for ComfyUI.
> L8: Load VRM / GLB / GLTF models directly in the browser, drag bones to pose them, animate poses/camera/lights on a keyf
> L9: You can also copy a pose from an image onto a VRM (SAM 3D Body via ComfyUI's native nodes) and let VRM models blink 

## 星数曲线

```mermaid
xychart-beta
    title "ketle-man/comfyui-vrm-pose-editor 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-27"]
    y-axis "stars" 17 --> 24
    line [18, 19, 20, 21, 22, 23, 23]
```

2026-11-28 18 → 2026-12-27 23（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9bf5476117af` · [字段定义](../../DATASET.md)*
