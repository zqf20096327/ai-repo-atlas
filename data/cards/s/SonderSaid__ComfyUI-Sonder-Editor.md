# SonderSaid/ComfyUI-Sonder-Editor

⭐ 57 · Python · GPL-3.0 · 推送 2026-11-26 · [GitHub](https://github.com/SonderSaid/ComfyUI-Sonder-Editor) · 个人维护

**ComfyUI 时间线视频编辑器：管理场景并迭代生成**

以 ComfyUI 自定义节点形式提供的时间线视频编辑工作室：用户在项目/场景/轨道结构中排列视频片段、声音、分段提示词、关键帧与角色/场景/声音参考，选中时间线区间后调用自身接入的 ComfyUI 工作流生成，结果以 take 形式回置时间线供对比与重做。编辑器自身不生成内容，依赖底层工作流与模型（内置 LTX、MiniMax H3、Wan、HunyuanVideo、CogVideoX 等模型模板），并提供渲染队列、批量控制、四窗格预览与时间线导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 项目—场景—时间线—轨道结构组织长视频生成，take 支持 A/B 对比与局部重做
- Workflow Controls/Modes 从编辑器内切换整套工作流设置，四窗格视口含采样器实时预览
- Reference Library 保持角色、地点、声音一致，图片可作关键帧放置
- 内置多模型模板约束帧数/FPS/分辨率/音频网格，附五个现成工作流与 Hugging Face 示例项目

## 适用场景

- 在时间线上迭代生成分场景的长视频项目
- 用参考库保持多镜头角色与配音一致
- 对已生成片段局部重做某一段而不丢弃其余部分

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Sonder Editor is a timeline-based video editing studio for ComfyUI, built for
> L11: applies. Then select any range of the timeline and generate it with your own
> L174: Sonder generates nothing itself, so what a project can do depends on the model

## 星数曲线

```mermaid
xychart-beta
    title "SonderSaid/ComfyUI-Sonder-Editor 星数(近 15 点)"
    x-axis ["2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 21 --> 60
    line [24, 25, 24, 27, 30, 41, 45, 48, 49, 51, 53, 55, 56, 57, 57]
```

2026-10-28 24 → 2026-11-30 57（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `7d8d58b22fac` · [字段定义](../../DATASET.md)*
