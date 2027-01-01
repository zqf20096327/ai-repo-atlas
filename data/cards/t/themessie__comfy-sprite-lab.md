# themessie/comfy-sprite-lab

⭐ 29 · Python · NOASSERTION · 推送 2026-11-17 · [GitHub](https://github.com/themessie/comfy-sprite-lab) · 个人维护

**游戏开发者用 ComfyUI 流水线生成 48×64 四方向像素画行走表**

基于 ComfyUI 的像素精灵生成流水库：从角色设计图出发，先用 Qwen-Image 2.1 生成四视角设计表，再用 Wan 2.2 图生视频生成各方向原地行走循环，按步态挑选 4 帧后经 k-centroid 无损 ÷8 降采样、调色板统一与轮廓细化清理，输出精灵表、Aseprite 风格 JSON、GIF 与 TexturePacker 表。另提供 forge.py 支持任意动画、1–8 方向、任意帧数与精灵尺寸。示例显示约 3 分钟/方向（12 GB 显存卡）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Wan 路线：Qwen-Image 2.1 设计表 + Wan 2.2 行走循环，Apache-2.0 可发布
- k-centroid ÷8 降采样加 32 色调色板与去杂点、头部锁定等清理规则
- forge.py 通用化：任意动画、1–8 方向、任意帧数与尺寸
- 按方向/种子/提示词缓存的剪辑缓存，调整帧数不耗 GPU 时间

## 适用场景

- 为 RPG 游戏生成四方向 48×64 行走精灵表
- 批量生成 idle/run/wave 等多种角色动画
- 用调色板索引图支持换色 shader

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Turn a character design into a **48×64, 4-direction RPG walk sheet that is real pixel art**: every pixel on the grid
> L25: |1|Walk loops|`gen_wan_walk.py`|Per direction, Wan 2.2 image-to-video walks in place from that view and back to it 

## 星数曲线

```mermaid
xychart-beta
    title "themessie/comfy-sprite-lab 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01"]
    y-axis "stars" 1 --> 31
    line [3, 24, 28, 29, 29]
```

2026-12-12 3 → 2027-01-01 29（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `b814a7db26ff` · [字段定义](../../DATASET.md)*
