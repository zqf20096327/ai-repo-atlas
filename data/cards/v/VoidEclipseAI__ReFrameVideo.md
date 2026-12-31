# VoidEclipseAI/ReFrameVideo

⭐ 50 · JavaScript · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/VoidEclipseAI/ReFrameVideo) · 个人维护 · 中文 README

**开源视频帧编辑与重生成工具包：移动/删除画面元素后由 AI 重绘全片**

分两部分运行：视频编辑器用 SAM 3.1 将视频中的人物和物体提取为可移动、缩放、删除的图层，并把编辑结果转为 rough cut、mask、参考图三类输入；ReFrameVideo LoRA 基于 MiniMax H3 训练，根据编辑结果重生成整段视频并填补空缺。需本地 Python 3.10+、FFmpeg 与 ComfyUI 环境，浏览器访问本地后端；仅 Windows 完整测试，后端无鉴权，仅限本机使用。单人项目，代码借助 AI 编程助手完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SAM 3.1 主体检测，将视频元素转为可编辑图层（可选 MatAnyone2 软边缘）
- 图层与时间轴编辑：剪切、变速 0.25–4×、冻结、倒放，AI Fill 重建被删除内容
- MiniMax H3 + ReFrameVideo LoRA 重生成整段视频，支持分段处理长视频
- 所有模型输入与 workflow_api.json 可导出，可在自有 ComfyUI 工作流中复用

## 适用场景

- 调整已有视频中人物和物体的位置、大小或删除它们
- 改变视频画幅比例并让模型填补新增区域
- 导出模型输入在自己搭建的 ComfyUI 工作流中生成

## 场景标签

`微调` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L13: ReFrameVideo is an open-source personal project that lets you freely change the picture of an existing video. Move,
> L15: - **A video editor**: uses SAM 3.1 to turn the elements of a video into layers that you edit freely, as in Photosho
> L16: - **The ReFrameVideo LoRA**: trained on MiniMax H3, it regenerates the whole clip from your edit and fills in the g

## 星数曲线

```mermaid
xychart-beta
    title "VoidEclipseAI/ReFrameVideo 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 54
    line [4, 13, 21, 24, 25, 31, 35, 39, 40, 41, 42, 43, 44, 45, 47, 50, 50]
```

2026-12-02 4 → 2026-12-31 50（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `39c353438e1f` · [字段定义](../../DATASET.md)*
