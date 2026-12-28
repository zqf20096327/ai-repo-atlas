# WaveSpeedAI/wavespeed-comfyui

⭐ 68 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/WaveSpeedAI/wavespeed-comfyui) · [官网](https://wavespeed.ai) · 组织维护

**ComfyUI 插件：在工作流中调用 WaveSpeed 托管的图像视频模型**

WaveSpeed AI 官方发布的 ComfyUI 自定义节点插件：通过统一的 Predictor 节点接入 1,000+ 托管模型，覆盖文生图、图生图、文生视频、视频转视频、文生音频、图生 3D 等类别。节点按模型 schema 自动生成参数，支持模糊搜索、模板工作流、任务等待与取消、账户余额与价格显示。使用需已安装 ComfyUI 及 wavespeed.ai 的 API key，生成在云端计费执行，本地无需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Predictor 节点接入 1,000+ 托管模型，参数按模型 schema 自动生成
- 覆盖文生图/图生图/文生视频/视频转视频/文生音频/图生 3D 等 20+ 类别
- 输出 IMAGE/VIDEO/AUDIO 张量，可与 ComfyUI 原生节点混合组链
- 提供 Result 节点按 task_id 取回已取消或已关闭会话的任务结果

## 适用场景

- 在 ComfyUI 工作流中用 Seedream、FLUX 等模型做文生图
- 搭建文生图→图像增强→图生视频的多阶段流水线
- 在无 GPU 的机器上通过云端模型生成图像视频音频
- 批量用文生音频模型生成音乐、配音与音效

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L1: # 🚀 ComfyUI-WaveSpeed: Universal AI Generation Plugin
> L20: - **Single Predictor Node** - Access 1,000+ hosted AI models through one node; a new node starts on a default image
> L38: - A WaveSpeedAI API key: create one at wavespeed.ai/accesskey

## 星数曲线

```mermaid
xychart-beta
    title "WaveSpeedAI/wavespeed-comfyui 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-09", "2026-12-13", "2026-12-27", "2026-12-28"]
    y-axis "stars" 63 --> 69
    line [64, 65, 66, 67, 68, 68]
```

2026-11-29 64 → 2026-12-28 68（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `31d3600d3ab9` · [字段定义](../../DATASET.md)*
