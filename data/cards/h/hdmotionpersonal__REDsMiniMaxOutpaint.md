# hdmotionpersonal/REDsMiniMaxOutpaint

⭐ 16 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/hdmotionpersonal/REDsMiniMaxOutpaint) · 个人维护

**ComfyUI 视频外绘扩展节点：画布拖拽扩展画面边界**

基于 ComfyUI 的自定义节点，使用 MiniMax H3 模型将视频画面扩展到原始画幅之外，支持纵横比预设、精确像素边距、参考图引导和文本提示。提供 Simple/Advanced 双模式编辑器、实时预览、原生 H3 滑动窗口（实验性）与 token 预算控制。除编辑器内使用外，还提供 headless HTTP API、Python CLI（离线生成待提交图）与便携 SKILL.md 供 agent 调用。依赖支持 MiniMax H3 的 ComfyUI 构建及 OpenCV 环境；内存优化需可选安装 ComfyUI-KJNodes。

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

- Canvas 拖拽与 32px 网格对齐的画幅扩展，支持比例锁定与裁切
- 参考图（最多 3 张）+ 文本提示引导扩展内容
- Headless HTTP API 与 Python CLI，支持 --check/--submit 分步提交
- 原生 H3 滑动窗口采样（实验性）与 VRAM 优化选项

## 适用场景

- 将横版视频一键重构为竖版/方形等投放格式
- 在视频画面外添加新场景元素（以参考图引导）
- 通过 API/CLI 批量提交外绘渲染任务

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Video outpainting for ComfyUI · MiniMax H3 · v1.1**
> L5: Extend a shot beyond its original frame. Drag the canvas edges, guide the new scene with text or images, and watch i
> L32: **MiniMaxH3VideoOutpaint** extends video borders from two inputs, `source_file` and `canvas`. Ask for a ratio, an e

## 星数曲线

```mermaid
xychart-beta
    title "hdmotionpersonal/REDsMiniMaxOutpaint 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-29"]
    y-axis "stars" 3 --> 17
    line [4, 14, 15, 16, 16]
```

2026-12-21 4 → 2026-12-29 16（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `37424b91d53d` · [字段定义](../../DATASET.md)*
