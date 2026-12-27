# 852wa/ComfyUI-AAP

⭐ 12 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/852wa/ComfyUI-AAP) · 个人维护

**ComfyUI 节点：从亮度或背景色生成图像透明度**

面向 ComfyUI 的自定义节点集，包含两个节点：按亮度生成透明度的 Advanced Alpha Processor 与按背景色去底的 Color to Alpha。亮度路径经 0.299/0.587/0.114 加权求灰度、反转与二值化，支持 gamma 校正、black removal 输出、legacy/straight 两种 alpha 模式；色度路径支持 white/black/custom 背景色与上下阈值。输入支持 RGB/RGBA/灰度张量、CPU 与 CUDA、float16/32 等，提供回归测试脚本与 MIT 许可。安装方式为放入 custom_nodes 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按亮度生成 alpha，支持反转、二值化阈值与 gamma 校正（1.0–3.0）
- Color to Alpha 节点按背景色去底，支持 white/black/自定义色与双阈值
- CPU/CUDA 运行，支持 RGBA 保留、mask 叠加与连番批量处理
- 提供独立于 ComfyUI 的 pytest 回归测试与 example 工作流 JSON

## 适用场景

- 把白底线稿/插图批量转为透明背景 PNG
- 去除扫描图或 JPEG 图里的背景色并合成到新背景
- 在 ComfyUI 工作流中保留原图透明度并输出 RGBA

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: 画像の明るさから透明度を作るComfyUIカスタムノードです。白背景の透過、グレースケール化、黒領域の除去、連番画像の一括処理に対応します。
> L54: 元のRGBに対して`0.299R + 0.587G + 0.114B`で明るさを求め、反転・二値化を適用します。その後、入力RGBAのアルファと任意の`1 - mask`を掛けます。元画像の透明度は二値化しないので、透明な部分が復
> L81: - CPU・CUDA上で動作し、画像の入力デバイスを維持します。float16、bfloat16、float32、float64入力をfloat32で計算します。

## 星数曲线

```mermaid
xychart-beta
    title "852wa/ComfyUI-AAP 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-26 12 → 2026-12-27 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fc6ff868506c` · [字段定义](../../DATASET.md)*
