# promptmastery/ComfyUI-PM-GOAT-Director

⭐ 67 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/promptmastery/ComfyUI-PM-GOAT-Director) · 组织维护

**ComfyUI 分镜台：逐段生成无限长 MiniMax H3 一镜到底视频**

面向 ComfyUI 的自定义节点扩展，用于把长视频写成片段列表并逐段生成：每段独立设置提示词、时长（1-15 秒）与 seed，上一段通过 H3 Motion Context 的上下文帧延续到下一段，可只重掷单段而不影响已批准片段。面板提供时间线、音频轨波形、片段内口型同步、每段最多 3 个音色参考、多 take 保存与对比、拼接成片与导出。依赖 NikoDemon80 的 H3 Motion Context（≥1.0.0）及另外两个 ComfyUI 节点包和一组需手动下载的 MiniMax H3 模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 片段级分镜：每段独立 prompt、时长与 seed，单段重掷不影响其余部分
- 逐段口型同步：音频切片写入 latent，最多 3 个音色参考
- take 管理：保留每次生成，可对比、替换、拼接成片
- 提供示例工作流与 7 个模型文件的下载清单

## 适用场景

- 在 ComfyUI 中制作 30 秒以上的连续长镜头视频
- 为对白视频做逐段口型同步
- 逐段打磨镜头、只重生成不满意的片段

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A storyboard desk for endless one-take MiniMax H3 videos (30 s, 60 s and longer), built on
> L112: - ComfyUI with MiniMax H3 support
> L121: `example_workflows/PM_GOAT_Director.json`: the desk wired to H3 Motion Context, Audio Lock and H3 Chain Upscale,

## 星数曲线

```mermaid
xychart-beta
    title "promptmastery/ComfyUI-PM-GOAT-Director 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 14 --> 71
    line [18, 41, 50, 54, 64, 65, 67]
```

2026-12-25 18 → 2027-01-01 67（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bbfc42734d9b` · [字段定义](../../DATASET.md)*
