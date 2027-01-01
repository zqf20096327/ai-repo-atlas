# vavo/minimax-h3-refmod-pilot

⭐ 13 · JavaScript · 推送 2026-10-09 · [GitHub](https://github.com/vavo/minimax-h3-refmod-pilot) · [官网](https://www.lorapilot.com) · 组织维护

**给 ComfyUI 用户的 MiniMax H3 角色参考视频生成工作流包**

为 ComfyUI 提供一套针对 MiniMax H3 的角色参考（RefMod）工作流与小型前端扩展：包含创建角色参考的工作流（上传 1–8 张照片、保存为可复用 RefMod 文件）和推理工作流（选择参考、编辑场景与分辨率/时长/种子后生成带音频视频）。安装方式为将仓库解压至 ComfyUI/custom_nodes/ 或经 ComfyUI Manager 以 Git URL 安装。依赖需原生支持 MiniMax H3 的 ComfyUI、两个自定义节点包及四个模型权重文件；不训练任何 LoRA 或模型权重，标注为开发预览状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 RefMod 创建与推理两个工作流，参考文件保存于 models/refmods/
- 前端照片上传扩展支持拖拽，无需浏览器插件与额外 Python 包
- 支持 0.4 MP 起、32 倍数分辨率与 5–15 秒时长（24 fps 帧网格）
- 不训练 LoRA 或模型权重，参考以编码方式生成

## 适用场景

- 在 ComfyUI 中用照片参考生成角色一致的短视频
- 把多张角色照片制作为可复用的 RefMod 参考文件
- 在 LoRA Pilot pod 环境中运行 H3 视频生成工作流

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Simple and intuitive ComfyUI workflows for MiniMax H3 character references, by LoRA Pilot.
> L25: **Generate a video:** choose references, edit the scene and settings, and view the output.
> L142: Development preview. The original generation path passed live text/vision encoding with three bundles (24 independ

## 星数曲线

```mermaid
xychart-beta
    title "vavo/minimax-h3-refmod-pilot 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-27", "2027-01-01"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-09 11 → 2027-01-01 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `68a11baf359e` · [字段定义](../../DATASET.md)*
