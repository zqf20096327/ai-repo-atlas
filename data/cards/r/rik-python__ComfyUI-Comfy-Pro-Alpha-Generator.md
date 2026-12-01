# rik-python/ComfyUI-Comfy-Pro-Alpha-Generator

⭐ 58 · Python · GPL-3.0 · 推送 2026-11-03 · [GitHub](https://github.com/rik-python/ComfyUI-Comfy-Pro-Alpha-Generator) · [官网](https://www.comfycompositing.com) · 个人维护

**ComfyUI 抠像节点：点击指定人物生成 4K 发丝级 alpha**

一个 ComfyUI 自定义节点，用于视频 rotoscoping 与 alpha 抠像：SAM3 负责选取并跟踪主体，LTX-2.5 alpha-gen 在去除其他人物后的画面上生成发丝级边缘，输出 16-bit alpha 与预乘合成结果，支持 EXR 输入输出并保留原始帧号。通过 1920x1088 原生分块重跑实现 4K 分辨率，带 overlap 模式处理人物交叉、边缘颜色重建输出干净预乘合成。需配合 ComfyUI-SAM3 与 ComfyUI-LTXVideo 节点及 Hugging Face 上的 Lightricks 模型（需接受许可），支持文本或点击指定任意主体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SAM3 选主体 + LTX-2.5 alpha-gen 画边缘的两段式抠像流程
- 原生 4K：沿主体边缘跑 1920x1088 分块并羽化融合
- overlap 模式处理人物交叉，quick/perfect 两档边缘颜色重建
- 运行后在节点上显示 QC 指标（边缘细节保留率、闪烁度）

## 适用场景

- 从复杂镜头中抠出单个指定人物用于合成
- 为 4K 素材生成带发丝细节的 alpha 通道
- 替换背景时去除原背景在软边缘的残留色
- 对狗、车等任意主体做文字提示或点击选择抠像

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L20: **One ComfyUI node that mattes one chosen person with generative-quality edges.** Click the subject on the plate:
> L21: SAM3 tracks it, LTX-2.5 alpha-gen draws the hair, and you get a 16-bit alpha plus a clean premultiplied comp.
> L22: Native 4K, EXR in and out, plate frame numbers kept, 12 GB VRAM.

## 星数曲线

```mermaid
xychart-beta
    title "rik-python/ComfyUI-Comfy-Pro-Alpha-Generator 星数(近 14 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-21", "2026-11-26", "2026-12-01"]
    y-axis "stars" 14 --> 62
    line [19, 32, 35, 36, 38, 18, 48, 50, 52, 55, 56, 57, 58, 58]
```

2026-10-29 19 → 2026-12-01 58（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `440fc122a630` · [字段定义](../../DATASET.md)*
