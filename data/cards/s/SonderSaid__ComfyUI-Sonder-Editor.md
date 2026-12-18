# SonderSaid/ComfyUI-Sonder-Editor

⭐ 63 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/SonderSaid/ComfyUI-Sonder-Editor) · 个人维护

**ComfyUI 的时间线视频编辑器：按场景组织长视频生成**

以 ComfyUI 自定义节点形式安装的编辑器，提供项目/场景/时间线/轨道的项目化结构，支持视频与音频轨道剪辑、逐帧关键帧、角色/地点/声音的 Reference 库、渲染队列与批量生成、时间线导出等。编辑器本身不生成内容（L174），生成由用户接入的 ComfyUI 工作流与所选模型完成；节点暴露输出端口供接线，并带五个预接线示例工作流。要求 ComfyUI 0.36.0 以上（L240-241），部分节点仅在支持 V3 API 的新版本加载（L233-235）。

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

- 时间线/场景/轨道/项目结构，含素材库与媒体恢复
- 图像作为关键帧，Reference 库保持角色、地点与声音一致
- Takes 机制支持生成结果的 A/B 对比与局部重做
- 内置 LTX、MiniMax H3、Wan、HunyuanVideo、CogVideoX 模型模板（L179-181）

## 适用场景

- 按场景组织长篇 AI 视频项目并迭代生成
- 只重做片段中某一段而保留其余镜头
- 在编辑器内切换文生视频/编辑/放大等工作流模式

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Sonder Editor is a timeline-based video editing studio for ComfyUI, built for
> L174: Sonder generates nothing itself, so what a project can do depends on the model
> L240: - **ComfyUI** — 0.10.1 was validated on ComfyUI **0.47.0** with frontend

## 星数曲线

```mermaid
xychart-beta
    title "SonderSaid/ComfyUI-Sonder-Editor 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 52 --> 64
    line [53, 55, 56, 57, 59, 58, 59, 60, 62, 63, 63]
```

2026-11-19 53 → 2026-12-18 63（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `96138e6e52cf` · [字段定义](../../DATASET.md)*
