# KazeKaze93/sd-comic-lettering

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/KazeKaze93/sd-comic-lettering) · 个人维护

**为 AI 生成漫画图自动排入对白、旁白与音效的扩展**

面向 AUTOMATIC1111 / Forge / reForge 与 ComfyUI 的双重形态工具：同一仓库提供 WebUI 扩展和 ComfyUI 自定义节点。它检测生成图像中的对话气泡并擦除乱码后填入用户文字，向画面直接排布带描边阴影的旁白与大字号倾斜的音效词，并内置可视化编辑器支持手绘任意形状气泡、沿笔刷曲线排字、37 种符号图形、拖拽微调与撤销。可在生成时全自动加字，也能对自有图片直接处理，无需生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测并擦除气泡中的乱码文字，按最大可容纳字号排入对白
- 同一编辑器以 WebUI 扩展与 ComfyUI 节点两种形态提供
- 手绘任意形状气泡、沿笔刷曲线排字、37 种形状符号
- 自动模式下生成即加字，也支持直接处理自有图片文件

## 适用场景

- 给 Stable Diffusion 生成的漫画填补可读对白
- 为插画添加旁白、拟声词和自定义气泡
- 把多张生成图拼成漫画页并统一加字

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Put your own words on a generated image, without opening an image editor.**
> L7: One repository, two hosts: an **extension for AUTOMATIC1111 / Forge / reForge** and a **custom node for ComfyUI**, w
> L88: |`From generation` / `Own image`|A list: which image is lettered. `From generation` is the one in the gallery of th

## 星数曲线

```mermaid
xychart-beta
    title "KazeKaze93/sd-comic-lettering 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c85fccf9296f` · [字段定义](../../DATASET.md)*
