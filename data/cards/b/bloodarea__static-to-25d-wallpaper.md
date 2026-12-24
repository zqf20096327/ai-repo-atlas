# bloodarea/static-to-25d-wallpaper

⭐ 4 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/bloodarea/static-to-25d-wallpaper) · 个人维护 · 中文 README

**将静态二次元插画转为 60fps 无缝循环 2.5D 动态壁纸 MP4 的 Agent Skill**

面向 AI Agent Harness 与本地 ComfyUI 工作流的端到端壁纸生成技能与脚本集：用 FLUX.1 Fill 两段式扩图补全非 16:9 原图并以金字塔回贴保住中心像素；MiniMax-H3 首尾同帧生成配合分层提示词锁死主体，通过 CFGGuider 锚点生成原生眨眼；再串接确定性动效叠加层、Real-ESRGAN 超分与 RIFE 插帧，输出 H.264 60fps 的 4K/2K/1080p MP4。仓库以 MIT 开源，上游模型许可需自行核对。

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

- FLUX.1 Fill 两段式无痕扩图，非 16:9 原图补全至标准比例
- MiniMax-H3 FLF2V 配合 CFGGuider 锚点生成原生眨眼
- 周期无缝闭合的确定性动效叠加脚本
- Real-ESRGAN 4× 超分 + RIFE v4.25 插帧，输出硬解兼容 MP4

## 适用场景

- 把喜欢的二次元插画做成 4K/2K/1080p 动态桌面壁纸
- 批量处理非 16:9 比例插画并保持主体清晰
- 生成首尾无缝循环、可被壁纸软件正常播放的 MP4

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: 将静态二次元插画转化为**高帧率（60fps）、无缝循环、硬解兼容的 16:9 多档 MP4 动态壁纸**（4K / 2K / 1080p）的自动化 Agent Skill 与脚本工具集。
> L7: - **定位**：一套面向 AI Agent Harness 与本地 ComfyUI 工作流的端到端动态壁纸生成技能。

## 星数曲线

```mermaid
xychart-beta
    title "bloodarea/static-to-25d-wallpaper 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `29b66d235ad6` · [字段定义](../../DATASET.md)*
