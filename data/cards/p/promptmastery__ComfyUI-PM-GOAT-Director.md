# promptmastery/ComfyUI-PM-GOAT-Director

⭐ 50 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/promptmastery/ComfyUI-PM-GOAT-Director) · 组织维护

**ComfyUI 分镜面板：逐段生成无限长 MiniMax H3 一镜到底视频**

面向 ComfyUI 用户的自定义节点与面板，将视频拍摄写成段落清单，每段各有提示词、时长与种子；逐段生成、预览、重掷并批准后接续下一段，单段不合格只需重掷该段。提供口型同步（音频切片写入 latent）、图像与声线参考、时间线状态标记、take 管理与接缝检查，最后拼接成片。依赖 ComfyUI 及 H3 Motion Context 等节点包，模型文件需自行下载。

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

- 逐段生成/批准的工作流，坏段只重掷单段
- 按音频轨自动切分为最长 15 秒的段落并做口型同步
- take 保留与换入、并排比较、接缝逐帧检查
- storyboard.json 可导入导出，工程文件集中管理

## 适用场景

- 在 ComfyUI 里做一镜到底长视频
- 配音驱动口型的角色短片制作
- 逐段迭代分镜直到每段满意再拼片

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A storyboard desk for endless one-take MiniMax H3 videos (30 s, 60 s and longer), built on
> L54: - **▶ Make** makes the selected segment and waits for you. **🎲 Re-roll** remakes it with a new seed (the old
> L66: **🐐 PM GOAT Director** builds the current segment's Reference to Video conditioning and AV latent itself (so the

## 星数曲线

```mermaid
xychart-beta
    title "promptmastery/ComfyUI-PM-GOAT-Director 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 15 --> 53
    line [18, 41, 50]
```

2026-12-25 18 → 2026-12-27 50（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `94592392ea6b` · [字段定义](../../DATASET.md)*
