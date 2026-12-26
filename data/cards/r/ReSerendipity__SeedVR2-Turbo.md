# ReSerendipity/SeedVR2-Turbo

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/ReSerendipity/SeedVR2-Turbo) · [官网](https://reserendipity.github.io/SeedVR2-Turbo/) · 组织维护 · 中文 README

**本地视频图像超分 Web/桌面应用：上传即可修复且数据不出机**

将字节跳动 Seed 团队与南洋理工大学 S-Lab 开源的 SeedVR2 单步扩散修复模型封装为独立本地 Web 应用与 Tauri v2 Windows 桌面程序，无需 ComfyUI 或外部推理服务。上传图片或视频即完成超分辨率与细节增强，推理在本机进行。提供 3B/7B/7B-Sharp 三档模型及 FP16/FP8 等量化变体，GPU Block Swap 使 3B FP8 可在 8 GB 显存运行。安装包不含推理环境与模型权重，首次使用需在应用内「下载管理」安装 Python+PyTorch 环境并下载模型；视频修复需另行安装 FFmpeg。架构为 FastAPI 后端加扩散推理引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三档模型（3B/7B/7B-Sharp），支持 FP16/FP8 及 MXFP8/NVFP4/INT8 量化变体
- GPU Block Swap 动态换入换出 Transformer 块，3B FP8 可在 8 GB 显存起步
- 单文件修复加文件夹批量扫描，进度持久化、中断可续跑
- 桌面版提供 seedvr2 status/check/models CLI，JSON 输出适合脚本与 AI agent 调用

## 适用场景

- 在本地把模糊图片和低清视频放大并增强细节
- 对整个文件夹的媒体批量跑超分任务并断点续跑
- 不能把数据传到云端的媒体修复场景

## 场景标签

`图像视频处理` `推理引擎` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L23: SeedVR2-Turbo 把字节跳动 Seed 团队与南洋理工大学 S-Lab 联合开源的 SeedVR2 单步扩散修复模型，包装成一个**独立运行的本地 Web 应用**：上传一张图片或一段视频，即可完成超分辨率与细节增强，数
> L178: SeedVR2-Turbo packages the SeedVR2 one-step diffusion restoration model (jointly open-sourced by ByteDance's Seed 

## 星数曲线

```mermaid
xychart-beta
    title "ReSerendipity/SeedVR2-Turbo 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-26"]
    y-axis "stars" 19 --> 27
    line [20, 21, 22, 23, 22, 24, 23, 24, 26, 26]
```

2026-11-27 20 → 2026-12-26 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d8561264483e` · [字段定义](../../DATASET.md)*
