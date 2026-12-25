# SonderSaid/ComfyUI-Sonder-Editor

⭐ 66 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/SonderSaid/ComfyUI-Sonder-Editor) · 个人维护

**ComfyUI 的时间线视频编辑节点：按场景组织长视频生成**

作为 ComfyUI 自定义节点提供的时间线编辑器：以项目/场景/时间线/轨道结构组织长视频创作，支持视频与音频轨道剪辑、随时间变化的提示词、图片关键帧、角色与场景的 Reference 复用，并可选中时间线任意区间用用户自己的 ComfyUI 工作流生成，结果以 take 形式落回时间线供 A/B 对比与重做。本身不执行生成，能力取决于所接的模型与工作流，内置 LTX、MiniMax H3、Wan、HunyuanVideo、CogVideoX 等模型模板约束时间线参数。需运行中的 ComfyUI（0.42+ 部分 UI 功能，V3 节点需较新构建）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 时间线编辑：视频/音频轨道、In/Out 区间重做、takes 对比
- 图片作为关键帧与 Reference 库保持角色/地点/声音一致
- 工作流 Controls/Modes 从编辑器内切换整套生成设置，最多四视口含采样器实时预览
- 内置多种模型模板（LTX/MiniMax H3/Wan/HunyuanVideo/CogVideoX），可自定义

## 适用场景

- 用 ComfyUI 工作流迭代生成分场景长视频
- 对已生成的片段保留可用部分、只重做指定区间
- 在长片中保持角色、场景与声音的一致性
- 剪辑整理画面与声音并导出成片

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Sonder Editor is a timeline-based video editing studio for ComfyUI, built for
> L173: Sonder generates nothing itself, so what a project can do depends on the model

## 星数曲线

```mermaid
xychart-beta
    title "SonderSaid/ComfyUI-Sonder-Editor 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 54 --> 67
    line [55, 56, 57, 59, 58, 59, 60, 62, 63, 65, 66, 66]
```

2026-11-26 55 → 2026-12-25 66（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a33bd3ddb664` · [字段定义](../../DATASET.md)*
