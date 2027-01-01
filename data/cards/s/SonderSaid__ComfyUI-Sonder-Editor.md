# SonderSaid/ComfyUI-Sonder-Editor

⭐ 68 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/SonderSaid/ComfyUI-Sonder-Editor) · 个人维护

**给 ComfyUI 用户的时序视频编辑器：按场景组织长视频生成**

以 ComfyUI 自定义节点形式提供的视频编辑工作室：项目—场景—时间线—轨道的层级结构，支持视频/音频轨道剪辑、随时间变化的 prompt、图片关键帧、角色/场景/声音的参考库，以及在时间线上选区后用用户自己的工作流生成，结果以 take 形式落回时间线做对比迭代。附带渲染队列、批量控制、时间线导出与可选的独立 Sonder App。README 明确其自身不生成任何内容，能力取决于所接的模型与工作流，内置 LTX、Wan、HunyuanVideo、MiniMax H3、CogVideoX 的模型模板。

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

- 时间线选区生成，take 落回时间线支持 A/B 对比迭代
- 参考库保持角色、场景与声音的一致性
- 内置多款视频模型的模板（帧数/FPS/分辨率约束）
- 五个示例工作流随 ComfyUI Templates 分发

## 适用场景

- 用 ComfyUI 工作流迭代生成一段长视频的各个场景
- 保持角色和场景在多个镜头中一致
- 保留满意的 take 只重做某一段片段
- 编辑或精修已有素材并配合音轨导出

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L173: Sonder generates nothing itself, so what a project can do depends on the model
> L55: You add one node, **Sonder Editor**. **Open Editor** on its card opens the
> L239: - **ComfyUI** — 0.11.0 was validated on ComfyUI **0.49.0** with frontend

## 星数曲线

```mermaid
xychart-beta
    title "SonderSaid/ComfyUI-Sonder-Editor 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 56 --> 69
    line [57, 59, 58, 59, 60, 62, 63, 65, 66, 67, 68, 67, 68]
```

2026-12-03 57 → 2027-01-01 68（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `36edbba2e26f` · [字段定义](../../DATASET.md)*
