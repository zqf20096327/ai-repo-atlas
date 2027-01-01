# FXTD-Studios/radiance

⭐ 265 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/FXTD-Studios/radiance) · [官网](https://www.fxtdstudios.com) · 组织维护

**为 ComfyUI 提供 HDR 生成、调色与交付的节点套件**

一套 ComfyUI 自定义节点，把 HDR 与色彩科学流程接入 ComfyUI：用 FLUX、Qwen-Image、Wan、LTX 等模型生成图像，用 RUDRA 模型或解析路径将 SDR 转 HDR，在内置 Viewer 中查看、对比与质检，并输出 32-bit EXR、HDR10 与 ProRes 母版到 Nuke 和 DaVinci Resolve。安装依赖 ComfyUI 与 ComfyUI Manager；40 个工作流中部分依赖本地 GPU，部分走 ComfyUI API 节点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SDR→HDR 双路径：RUDRA 学习型 ACES 2 模型或无模型解析路线
- 内置 Viewer 提供查看、对比、检查与调色等 Pro tools
- 支持交付 EXR、HDR10/HDR10+、ProRes 母版到 Nuke 与 Resolve
- 121 个节点，附带 40 个现成工作流

## 适用场景

- 把 ComfyUI 生成的图像转成 HDR 母版供后期使用
- 将 SDR 照片或视频重制为 ACES 2.0 HDR
- 在 ComfyUI 内完成调色与画面质检

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: Generate in HDR, grade and review like a finishing suite, and deliver masters to Nuke and DaVinci Resolve, without l
> L20: Radiance adds HDR to ComfyUI: **generate** with FLUX 3 Klein, Qwen-Image, Wan and LTX, **turn SDR into HDR** with R
> L103: **See all 40 workflows →** 15 run on your own GPU; 25 generate with a ComfyUI API node (Nano Banana, Seedance, Veo

## 星数曲线

```mermaid
xychart-beta
    title "FXTD-Studios/radiance 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 261 --> 267
    line [262, 264, 265, 264, 265, 266, 265, 265]
```

2026-12-02 262 → 2027-01-01 265（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4e2bf3a2d66b` · [字段定义](../../DATASET.md)*
