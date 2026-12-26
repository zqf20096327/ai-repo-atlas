# ReSerendipity/SeedVR2-Turbo

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ReSerendipity/SeedVR2-Turbo) · [官网](https://reserendipity.github.io/SeedVR2-Turbo/) · 组织维护 · 中文 README

**本地视频与图像超分工具：上传素材即完成修复，数据不出本机**

将字节跳动 Seed 团队与南洋理工大学 S-Lab 开源的 SeedVR2 单步扩散修复模型包装为独立本地应用：Web UI 或 Tauri v2 Windows 桌面壳 + FastAPI 后端 + 扩散推理引擎，上传图片/视频完成超分与细节增强，全程本地推理。提供 3B/7B/7B-Sharp 三档模型及 FP8 等量化变体，GPU Block Swap 使 3B FP8 可在 8 GB 显存运行；支持批量扫描与断点续跑，首次启动需在应用内下载推理环境与模型，视频修复需另装 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三档模型（3B/7B/7B-Sharp）与 FP16/FP8、MXFP8/NVFP4/INT8 量化变体
- GPU Block Swap 动态换入换出 Transformer 块，3B FP8 最低 8 GB 显存
- 文件夹批量扫描与 data/checkpoints 断点续跑
- 桌面版 Agent CLI（seedvr2 status/check/models）输出 JSON 与语义退出码

## 适用场景

- 把本地老照片或模糊视频超分修复，且不想把素材上传云端
- 批量处理一个文件夹的图片修复任务并支持中断续跑
- 低显存显卡（8 GB）上以量化模型运行视频超分
- 用脚本或 AI agent 查询应用状态与可用模型

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L23: SeedVR2-Turbo 把字节跳动 Seed 团队与南洋理工大学 S-Lab 联合开源的 SeedVR2 单步扩散修复模型，包装成一个**独立运行的本地 Web 应用**：上传一张图片或一段视频，即可完成超分辨率与细节增强，数
> L29: - **视频与图像修复**：基于单步扩散模型的超分辨率与细节增强，本地推理、数据不出机器。
> L61: **整体架构** —— 浏览器/桌面壳 → FastAPI 后端 → 扩散推理引擎（DiT + Video VAE + Block Swap），本地存储模型、历史与输出。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ce7158db238c` · [字段定义](../../DATASET.md)*
