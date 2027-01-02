# promptmastery/ComfyUI-PM-GOAT-Director

⭐ 67 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/promptmastery/ComfyUI-PM-GOAT-Director) · 个人维护

**ComfyUI 分镜台：逐段生成拼接 MiniMax H3 长镜头视频**

面向 ComfyUI 的自定义节点包，提供分镜工作台：把整段拍摄写成段落列表，每段含各自提示词、时长与种子，逐段生成并可在面板中重掷、比较与替换 take，已批准段落保持不变；支持将多段链成连续镜头（30s/60s 及更长）、按上传音频逐段对口型、每段挂图像与音色参考，最后把已批准段落拼接成片。包含 Director 与 Audio Lock 两个节点，依赖 H3 Motion Context 等 ComfyUI 节点包与 MiniMax H3 模型文件。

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

- 段落链式拼接实现不限长度的一镜到底视频
- 逐段对口型：按音频轨道切片写入 latent（Audio Lock 节点）
- 每段保留全部 take，可回换而不影响其他段落
- 时间线按真实比例绘制，支持按音频自动切分为 ≤15s 段落

## 适用场景

- 生成 30 秒以上连续长镜头 AI 视频
- 按上传歌曲逐段生成角色对口型片段
- 单段不满意时只重掷该段而不重跑整片
- 在 ComfyUI 面板中做分镜项目管理与成片导出

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A storyboard desk for endless one-take MiniMax H3 videos (30 s, 60 s and longer), built on
> L68: **🐐 PM GOAT Director** builds the current segment's Reference to Video conditioning and AV latent itself (so the

## 星数曲线

```mermaid
xychart-beta
    title "promptmastery/ComfyUI-PM-GOAT-Director 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 71
    line [18, 41, 50, 54, 64, 65, 67, 67]
```

2026-12-25 18 → 2027-01-02 67（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `700c0665ffc8` · [字段定义](../../DATASET.md)*
