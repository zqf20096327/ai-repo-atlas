# hdmotionpersonal/REDsMiniMaxOutpaint

⭐ 18 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/hdmotionpersonal/REDsMiniMaxOutpaint) · 个人维护

**ComfyUI 视频外扩节点：用 MiniMax H3 扩展视频画幅**

面向 ComfyUI 的自定义节点，使用 MiniMax H3 模型将视频画面扩展到原始边界之外，支持竖屏/横屏/方屏等比例重构。提供 Simple/Advanced 两种编辑模式（画布拖拽、提示词、LoRA、采样与内存控制）、最多三张参考图引导、原生滑动窗口处理长片段，并附带无头 HTTP API、Python CLI 与可移植 SKILL.md 供 agent 调用。需要支持 MiniMax H3 的 ComfyUI 构建与 OpenCV 环境，模型权重通过节点内面板下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 画布拖拽式视频外扩，支持比例锁定、裁剪与 32px 网格对齐
- 无头 HTTP API 与 Python CLI（--check/--submit）可在不开编辑器的情况下提交渲染
- 可移植 SKILL.md 供 agent 直接调用外扩能力
- 原生滑动窗口模式处理长片段（v1.1 实验性）

## 适用场景

- 把一条横屏素材重构为竖屏或方形用于多平台发布
- 用参考图引导把新人物/场景扩展进画面
- 通过 API 批量处理视频画幅而不打开编辑器

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Video outpainting for ComfyUI · MiniMax H3 · v1.1.2**
> L5: Extend a shot beyond its original frame. Drag the canvas edges, guide the new scene with text or images, and watch i
> L32: **MiniMaxH3VideoOutpaint** extends video borders from two inputs, `source_file` and `canvas`. Ask for a ratio, an e

## 星数曲线

```mermaid
xychart-beta
    title "hdmotionpersonal/REDsMiniMaxOutpaint 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 19
    line [4, 14, 15, 16, 17, 18, 18]
```

2026-12-21 4 → 2027-01-01 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7251802d05aa` · [字段定义](../../DATASET.md)*
