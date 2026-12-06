# underworldhistory1-ctrl/minimax-h3-interface

⭐ 39 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/underworldhistory1-ctrl/minimax-h3-interface) · [官网](https://underworldhistory1-ctrl.github.io/minimax-h3-interface/) · 个人维护

**自托管 ComfyUI 工作台：生成 MiniMax H3 带音频视频与 Qwen 图像**

基于 ComfyUI 的自托管浏览器工作台，运行于 Windows/Linux NVIDIA GPU 机器或服务器。支持文生视频（含原生音频）、图生视频、参考视频、视频延长与精修，以及 Qwen Image 2.1 的文生图与图像编辑（最多十个参考图）。从用户选择构建 ComfyUI 图并预检缺失能力与不兼容组合；Pika Flex Turbo 以本地 LoRA 提供 2/4/8 步加速档位；附带 MCP 桥（预览）供助手客户端检查与准备生成任务。源码克隆加启动器脚本安装，模型权重需较大存储、内存与显存。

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

- 文本/图像/参考到视频生成，MiniMax H3 原生音频
- Pika Flex Turbo 以本地 LoRA 提供 8-step HD 等 4 个加速档位
- Qwen Image 2.1 文生图与图像编辑，支持至多十个参考图
- MCP 桥提供 h3_get_status 等 9 个工具检查与提交生成任务

## 适用场景

- 自建 GPU 服务器上生成带音频的视频短片
- 用参考图与角色组做一致性视频与故事板
- 通过 MCP 客户端远程检查和准备生成任务

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A self-hosted ComfyUI studio for MiniMax H3 video with native audio, Pika Flex Turbo acceleration, and Qwen Image 
> L37: |**Text to video**|MiniMax H3 video and native audio from a prompt|
> L41: |**Qwen Image 2.1**|Text-to-image and image editing with up to ten references, per-image instructions and reusable 

## 星数曲线

```mermaid
xychart-beta
    title "underworldhistory1-ctrl/minimax-h3-interface 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-27", "2026-11-29", "2026-12-06"]
    y-axis "stars" 31 --> 40
    line [32, 34, 35, 36, 37, 38, 39, 39]
```

2026-11-08 32 → 2026-12-06 39（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5cd140dbaf42` · [字段定义](../../DATASET.md)*
