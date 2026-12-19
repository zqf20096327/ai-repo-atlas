# pixelaigc/ComfyUI-MiniMax-H3-pi-H3-Workflow

⭐ 230 · 推送 2026-12-10 · [GitHub](https://github.com/pixelaigc/ComfyUI-MiniMax-H3-pi-H3-Workflow) · [官网](https://pixelaigc.cc) · 个人维护 · 中文 README

**给 ComfyUI 用户提供 MiniMax H3 首尾帧音视频同步生成的加速工作流**

一个面向 ComfyUI 的 MiniMax H3 FL2VA 工作流集合：根据提示词与首尾帧生成带同步音频的视频，通过 pi-H3 Adapter 将采样压缩到 2/4 步，并用 Sol 稀疏注意力加速采样、DWD Decode 跳过视频 VAE 直接预测像素以降低解码压力。提供 pi-H3 1.0 与 1.5 两代工作流文件及完整模型下载表，在 RTX 3060 12GB 与 RTX 4070 上做过实测；1.0 与 1.5 的 LoRA Adapter 不通用，且仓库不含模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 首尾帧约束下生成视频与音频同步内容，支持 2/4 步蒸馏 Adapter 切换
- Sol Block Sparse Attention 加速采样，DWD Decode 跳过视频 VAE 降低显存压力
- 提供 RTX 3060 12GB / RTX 4070 实测参数与模型放置目录结构
- 1.5 版新增 noise_seed 输入支持固定复现

## 适用场景

- 低显存显卡上生成首尾帧驱动的带音频视频
- 用首尾帧模拟参考生视频保持角色一致性
- 需要快速迭代对比提示词与步数的视频生成实验

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L17: 这是一个面向 **MiniMax H3** 的 ComfyUI **FL2VA（First/Last Frame to Video and Audio）** 工作流集合：根据提示词与首帧、尾帧生成带同步音频的视频，并通过 pi-H
> L33: - 使用 Sol Block Sparse Attention 加速采样，可绕过改用 Dense Attention
> L34: - 使用 DWD Decode 在最后一步直接预测像素、跳过视频 VAE，降低长视频解码压力

## 星数曲线

```mermaid
xychart-beta
    title "pixelaigc/ComfyUI-MiniMax-H3-pi-H3-Workflow 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 29 --> 248
    line [47, 80, 82, 87, 108, 122, 123, 149, 170, 174, 177, 179, 183, 187, 191, 193, 194, 195, 201, 224, 230]
```

2026-11-25 47 → 2026-12-19 230（+183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ca150a497bd5` · [字段定义](../../DATASET.md)*
