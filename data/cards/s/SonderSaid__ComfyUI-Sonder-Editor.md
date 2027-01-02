# SonderSaid/ComfyUI-Sonder-Editor

⭐ 68 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/SonderSaid/ComfyUI-Sonder-Editor) · 个人维护

**ComfyUI 的时间线视频编辑器：分场景迭代生成长视频**

以 ComfyUI 自定义节点形式提供的视频编辑工作室：项目—场景—时间线—轨道的层级结构，支持视频/音频轨道剪辑、随时间变化的提示词、图片关键帧、角色/场景/声音的 Reference 复用，以及渲染队列与批量生成。生成结果以 take 形式落回时间线，可与旧结果 A/B 对比后保留或重做。自身不做生成（L173），依赖用户在下方接入的 ComfyUI 工作流与模型；内置 LTX、Wan、HunyuanVideo、MiniMax H3 等模型模板约束时间线参数。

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

- 时间线组织场景、镜头与提示词，选中区间按自有工作流生成
- Takes 机制：结果落回时间线，支持对比、保留或局部重做
- Reference Library 保持角色、地点与声音一致
- 内置 LTX/MiniMax H3/Wan/HunyuanVideo/CogVideoX 模型模板

## 适用场景

- 分场景迭代生成长视频并逐段重做不满意的镜头
- 用参考库保持角色与声线在多个镜头中一致
- 在编辑器内直接切换文生视频、编辑、放大等工作流设置

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Sonder Editor is a timeline-based video editing studio for ComfyUI, built for
> L173: Sonder generates nothing itself, so what a project can do depends on the model

## 星数曲线

```mermaid
xychart-beta
    title "SonderSaid/ComfyUI-Sonder-Editor 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 56 --> 69
    line [57, 59, 58, 59, 60, 62, 63, 65, 66, 67, 68, 67, 68, 68]
```

2026-12-04 57 → 2027-01-02 68（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `888a9b7efdb7` · [字段定义](../../DATASET.md)*
