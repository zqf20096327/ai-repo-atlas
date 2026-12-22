# aaalll12322/ComfyUI-MiniMaxH3-FP16Safe

⭐ 24 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/aaalll12322/ComfyUI-MiniMaxH3-FP16Safe) · 个人维护 · 中文 README

**让 MiniMax H3 在 V100 等 fp16 硬件上稳定快速出图/出视频的 ComfyUI 插件**

ComfyUI 自定义节点，针对官方仅支持 bf16/fp32 的 MiniMax H3 视频（fl2va/ref2va）与图片 DiT 模型，在无 bf16/fp8 硬件（如 V100 sm_70）上以 fp16 计算运行：残差流与 Norm 升 fp32 保稳定，大矩阵乘保持 fp16 走 Tensor Core，配合 2 的幂固定缩放与 isfinite 保险丝防止 NaN 黑图。安装方式为 git clone 到 custom_nodes，需 ComfyUI 包含 PR #15224；提供示例工作流、debug_nan/profile 调试开关与故障排查表。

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

- fp16 残差流升 fp32 + 大矩阵乘 fp16（Tensor Core）的混合精度策略
- 2 的幂固定缩放替代逐层扫描，保险丝机制保证不输出 NaN
- 长序列分块 MLP 控制激活峰值（~9GB），适配 16GB 显存
- debug_nan 与 profile 开关用于故障定位与瓶颈分析

## 适用场景

- 在 V100 上以接近 fp16 的速度运行 MiniMax H3 文生视频/参考图生视频
- 在无 bf16 硬件上运行 MiniMax H3 文生图（1MP-16MP）
- 排查 fp16 采样 NaN 黑图问题

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **MiniMax H3 音视频 / 图像 DiT 的 fp16 稳定性 + 速度优化插件（ComfyUI 自定义节点）· v6.9.0**
> L7: 在 **V100（sm_70，无 bf16/fp8 硬件）** 或任何强制 fp16 计算的机器上，让 MiniMax H3（`comfy/ldm/minimax`，PR #15224）的**视频模型**（fl2va / ref2v
> L23: 重启 ComfyUI。工作流中在 `MiniMaxH3` 分类下找到 **"MiniMax H3 FP16 Safe"** 节点。

## 星数曲线

```mermaid
xychart-beta
    title "aaalll12322/ComfyUI-MiniMaxH3-FP16Safe 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-29", "2026-12-12", "2026-12-16", "2026-12-22"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 24, 24]
```

2026-11-23 22 → 2026-12-22 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fc465c4a9fea` · [字段定义](../../DATASET.md)*
