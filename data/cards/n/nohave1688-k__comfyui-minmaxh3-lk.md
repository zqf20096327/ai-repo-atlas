# nohave1688-k/comfyui-minmaxh3-lk

⭐ 4 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/nohave1688-k/comfyui-minmaxh3-lk) · 个人维护 · 中文 README

**ComfyUI 的 MiniMax H3 视频+音频长视频一体化节点包**

在 T8mars 与 Yuishi1 开源工作基础上重建的 ComfyUI 自定义节点包（v3.0.0，11 个节点，MIT 许可），面向 MiniMax H3 混合 Ref2VA 模型的分段多镜头音视频联合生成长片。机制上采用 T8 式两跑高清化：一跑分段引导生成草稿、潜空间放大至约 1080p、二跑逐镜精修，全程携带打包 AV 潜空间；提供文档导入分镜（模板/skill 包由豆包/通义千问类助手代写）、逐镜重掷与逐镜缓存、超长片流式解码落盘。需 ComfyUI 环境与 MiniMax H3 相关 checkpoint。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打包 AV 潜空间贯穿两跑，视频+音频联合生成与联合解码
- 文档导入即结果：md/txt/docx 脚本直接覆盖分镜矩阵，附模板与 skill 包下载
- 逐镜重掷与逐镜缓存：仅重采样列出的镜头，其余命中缓存
- 自动流式解码落盘，长片解码不超内存；默认 h264_nvenc 编码并自动回退 libx264

## 适用场景

- 用 ComfyUI 生成超过单次时长上限的多镜头长视频（含音频）
- 写好分镜脚本文档后一键导入生成整片，再逐镜微调重跑
- 草稿审看后中继到二跑逐镜精修出高清成片

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L16: > Segmented multi-shot **audio+video** generation for the MiniMax H3 hybrid
> L44: |`LKH3Composer`|MiniMaxH3 Long-Video Composer (LK)|One-stop composition: whole-film prompt + model pick + shot coll
> L53: |`LKH3AVDecode`|MiniMax-H3 AV Decode & Save (LK)|Packed AV latent → frames + audio + final mp4. Auto mode: short fi

## 星数曲线

```mermaid
xychart-beta
    title "nohave1688-k/comfyui-minmaxh3-lk 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-17", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-07 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `22e5b81aff8b` · [字段定义](../../DATASET.md)*
