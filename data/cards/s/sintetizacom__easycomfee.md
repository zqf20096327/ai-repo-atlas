# sintetizacom/easycomfee

⭐ 29 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/sintetizacom/easycomfee) · 组织维护

**面向创作者的 ComfyUI 一站式生成工作室：图/视频/音乐/配音**

在 ComfyUI 之上提供单提示词界面，用户选择模式、输入文本或拖入文件即可生成，节点图保留在 Advanced 标签。功能覆盖文生图、图片编辑（12 个工具）、文/图生视频、LTX 工作流、口型同步、音乐生成、语音合成与视频角色替换，核心依赖 Lightricks 的开放 LTX 模型及 Qwen Image Edit、TRELLIS 2、SAM 3 等开源权重模型；内置安装器按功能下载所需模型与自定义节点。可在本地 GPU（含 8 GB 显存）或 Comfy Cloud 运行，提供 Windows 一键安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单提示词界面封装 ComfyUI，内置安装器按需下载模型与自定义节点
- 覆盖图像、视频、VFX、口型同步、音乐、语音、视频换角色等生成功能
- 本地 GPU 或 Comfy Cloud 双路径，生成前显示价格（Free/云端估算）
- 提供 Blender 桥接流程：灰色块渲染经 layout-to-render IC-LoRA 转为视频镜头

## 适用场景

- 在本地显卡上做文生图、图生视频与照片编辑
- 把 Blender/Unreal 灰盒渲染转成带风格的视频镜头
- 给静帧加口型同步、配乐与音效
- 小显存显卡上跑轻量模型包，超出部分走 Comfy Cloud

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source, Higgsfield-style creative studio that runs on ComfyUI, on your own GPU or on Comfy Cloud.**
> L5: EasyComfee puts a clean, one-prompt interface in front of ComfyUI. You pick a mode, type a line or drop a file, and 
> L103: ## What it does

## 星数曲线

```mermaid
xychart-beta
    title "sintetizacom/easycomfee 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 22 --> 30
    line [23, 24, 25, 26, 28, 29, 29]
```

2026-11-30 23 → 2026-12-29 29（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `79d1c384e3b9` · [字段定义](../../DATASET.md)*
