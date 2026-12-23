# lueluelue12138/ComfyUI-SHARP-Portrait

⭐ 21 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/lueluelue12138/ComfyUI-SHARP-Portrait) · 个人维护 · 中文 README

**ComfyUI 节点包：单张人物照片换视角并精修细节**

ComfyUI 自定义节点包，将单张人物照片用 Apple SHARP 建立高斯模型，在 3D 相机中拖动取景换角度，再用 Qwen Image 2.1 Turbo INT8 与 Splat Repair LoRA 修补缺损区域，并通过遮罩与原图/特写参考精修细节。支持 dolly zoom 透视联动、关键帧轨迹补间与逐帧导出（PNG + transforms.json），提供 Sharp GUI 图库工作台便于局域网多设备操作。已验证环境为 Windows、Python 3.12、NVIDIA CUDA、12 GB 显存，其他平台尚未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单图建高斯、3D 相机取景、AI 修补的完整工作流，各阶段可独立操作
- 自由遮罩与双图参考（新机位成图 + 原图/特写）精修细节
- 相机关键帧轨迹补间，逐帧导出粗图或修复图并保存 transforms.json
- 可选提示词优化分支，经 llama-cpp-python 加载 GGUF 模型补写修补提示词

## 适用场景

- 给单张人物照片换拍摄角度并补全缺损的脸部、背景
- 导出相机轨迹生成多机位人物图序列
- 在 ComfyUI 中通过遮罩与参考图做局部细节精修

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Interactive single-photo portrait novel-view synthesis with Apple SHARP, Gaussian splatting, Qwen-Image 2.1 Turbo 
> L79: 已验证开发环境为 Windows、Python 3.12、NVIDIA CUDA、ComfyUI 0.42.5、前端 1.55.18，使用 12 GB 显存笔记本。其他平台尚未验证。高分辨率与大参考图会增加内存、显存及时间开销。

## 星数曲线

```mermaid
xychart-beta
    title "lueluelue12138/ComfyUI-SHARP-Portrait 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-23"]
    y-axis "stars" 10 --> 22
    line [11, 12, 15, 16, 17, 18, 19, 20, 21, 21]
```

2026-11-26 11 → 2026-12-23 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `763a5f5a3199` · [字段定义](../../DATASET.md)*
