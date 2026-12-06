# Anil-matcha/seedance2-comfyui

⭐ 50 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Anil-matcha/seedance2-comfyui) · [官网](https://muapi.ai/playground/seedance-2.0-mini-image-to-video) · 个人维护

**在 ComfyUI 中调用 Seedance 2.0/2 Mini 生成视频的节点包**

提供一组 ComfyUI 自定义节点与示例工作流，通过 MuAPI 调用 ByteDance Seedance 2.0 与 2 Mini 模型，支持文生视频、图生视频（最多 9 张参考图）、多模态 Omni Reference（图/视频/音频引用）、角色一致性表与视频续写、结果保存。需要 muapi.ai 的 API key，计费按秒计。Seedance 2.5 原生节点在另一个配套仓库提供；Seedance 3.0 尚未上线。MIT 许可，通过 ComfyUI Manager 或 git clone 安装。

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

- 文生视频/图生视频节点，图生视频支持最多 9 张参考图
- Omni Reference 节点可组合图片、视频片段与音频引用
- 角色一致性：生成 4K 角色表并在提示词中以 @character:<id> 引用
- Save Video 节点下载视频并输出 IMAGE 帧供后续节点使用

## 适用场景

- 在 ComfyUI 工作流里用文本或参考图生成 Seedance 视频
- 从参考照片生成角色表并批量产出角色一致的视频场景
- 续写已生成的视频或下载输出帧做后期处理

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: > **Seedance 2.5 ComfyUI and Seedance 2.0 custom nodes** — generate ByteDance Seedance videos directly inside ComfyU
> L18: **This repo:** ComfyUI nodes and workflows for Seedance 2.0, 2.5 and 2 Mini.
> L59: Seedance 2.0 is ByteDance's latest video generation model, capable of producing high-quality, photorealistic videos

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/seedance2-comfyui 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-14", "2026-12-06"]
    y-axis "stars" 48 --> 51
    line [50, 49, 50, 50]
```

2026-11-06 50 → 2026-12-06 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4a9f2880be40` · [字段定义](../../DATASET.md)*
