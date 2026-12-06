# WaveSpeedAI/wavespeed-comfyui

⭐ 65 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/WaveSpeedAI/wavespeed-comfyui) · [官网](https://wavespeed.ai) · 组织维护

**ComfyUI 插件节点：在工作流中调用 WaveSpeed 托管的数百个图像/视频生成模型**

WaveSpeed AI 官方 ComfyUI 自定义节点，通过单一 Predictor 节点接入 600+ 托管模型，覆盖文生图、图生图、文生视频、视频增强、文生音频、图生 3D 等 20+ 类别。参数按模型 schema 自动生成，支持模糊搜索、张量自动上传 CDN、URL 输出经 Preview 节点转回 IMAGE/VIDEO 张量，可与 ComfyUI 原生节点串联多级管线。需已有 ComfyUI 与 WaveSpeed API key（有免费额度），生成在云端托管服务上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Predictor 节点接入 600+ 托管模型，覆盖 20+ 生成类别
- 按模型 schema 自动生成动态参数，支持数组与尺寸参数处理
- 张量自动转换上传 CDN，URL 输出可经 Preview 节点转回张量
- 支持工作流保存/恢复与多级 WaveSpeed 节点串联

## 适用场景

- 在 ComfyUI 工作流里调用 Seedance、Wan 等托管模型生成视频
- 搭建文生图→图增强→图生视频的多阶段生成管线
- 在 Krita AI Diffusion 中通过自定义图工作流使用这些模型

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L20: - **Single Predictor Node** - Access 600+ AI models through one node
> L34: - ComfyUI installed
> L78: 1. Get your API key from WaveSpeed AI

## 星数曲线

```mermaid
xychart-beta
    title "WaveSpeedAI/wavespeed-comfyui 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-30", "2026-12-06"]
    y-axis "stars" 63 --> 66
    line [65, 64, 65, 65]
```

2026-11-06 65 → 2026-12-06 65（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a60f7e07605f` · [字段定义](../../DATASET.md)*
