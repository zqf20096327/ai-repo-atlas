# VoidEclipseAI/ReFrameVideo

⭐ 50 · JavaScript · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/VoidEclipseAI/ReFrameVideo) · 个人维护 · 中文 README

**视频图层编辑器+LoRA：改动视频内容后由 AI 重生成整段画面**

面向已有视频的画面级编辑工具，分两部分：编辑器用 SAM 3.1 把人物与物体切为可移动、缩放、删除的图层，参考图控制最终镜头；配套 MiniMax H3 上训练的 LoRA，按粗剪、逐帧掩码与首帧参考重生成整段视频并填补空缺。模型推理经由本机 ComfyUI 运行，支持接入自有 ComfyUI 工作流或云 API 并导出全部模型输入。README 注明仅 Windows 全面测试、后端无鉴权不可暴露公网。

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

- SAM 3.1 主体检测，人物/物体切为可自由编辑的图层
- MiniMax H3 + 自训 LoRA 按粗剪+掩码+首帧重生成视频
- 虚拟相机（推/摇/手持/鱼眼）与图层时间轴动画
- 可接入自有 ComfyUI 工作流或云 API，模型输入可导出

## 适用场景

- 移动、缩放或删除视频里的人物与物体后重生成画面
- 把已有素材改成新画幅（如 1:1）并由 AI 补画新区域
- 给现有镜头添加推拉摇移等虚拟运镜

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L13: ReFrameVideo is an open-source personal project that lets you freely change the picture of an existing video. Move,
> L34: - **Generate video**: MiniMax H3 + the ReFrameVideo LoRA regenerate the whole clip; long videos can be edited in se
> L41: 1. **Set up ComfyUI**: install the models listed in the installation guide; copy `comfyui/ComfyUI-Reframe/` into Co

## 星数曲线

```mermaid
xychart-beta
    title "VoidEclipseAI/ReFrameVideo 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 10 --> 53
    line [13, 21, 24, 25, 31, 35, 39, 40, 41, 42, 43, 44, 45, 47, 50, 50]
```

2026-12-03 13 → 2027-01-01 50（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0ec24cebcd0e` · [字段定义](../../DATASET.md)*
