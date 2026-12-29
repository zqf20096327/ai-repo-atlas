# pizurny/ComfyUI-AV-Handles

⭐ 26 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/pizurny/ComfyUI-AV-Handles) · 个人维护

**ComfyUI 节点：为视频扩散模型添加/移除同步音频的稳定帧**

一组 ComfyUI 自定义节点，用于在视频扩散工作流前后管理 handle 帧：Add 节点在序列首帧前重复首帧并同步插入音频静音，Trim 节点在处理后移除，恢复原始时长；支持 WAN (4n+1)、LTX2 (8n+1)、MiniMax H3 (17n+5) 帧数取整模式，支持自动检测 FPS 或手动指定，可单独处理纯音频。零额外 Python 依赖，仅使用 ComUI 已带的 PyTorch，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Add/Trim 两节点配合，handle_added 输出自动同步 Trim 的帧数
- 支持 WAN/LTX2/MiniMax H3 三种模型帧数兼容取整
- 纯音频工作流：仅接音频输入并手动指定 FPS
- 零额外依赖，自动 CPU/CUDA 兼容，1D/2D/3D 音频张量处理

## 适用场景

- WAN S2V 等视频扩散工作流首帧不稳定时添加 handle 帧后再裁剪
- 视频生成中保持音频与视频时长精确对齐
- 将帧数取整到特定视频扩散模型要求的数值网格

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L13: Audio/Video handle management for ComfyUI workflows
> L17: Video diffusion models (WAN S2V, WAN Fun Control, LTX2, etc.) often need a few frames to stabilize before producing

## 星数曲线

```mermaid
xychart-beta
    title "pizurny/ComfyUI-AV-Handles 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-26 26 → 2026-12-29 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1a4bb3c7a7df` · [字段定义](../../DATASET.md)*
