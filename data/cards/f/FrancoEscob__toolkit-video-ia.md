# FrancoEscob/toolkit-video-ia

⭐ 9 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/FrancoEscob/toolkit-video-ia) · 个人维护

**给 Claude Code 用户的 AI 视频编辑技能包：剪、字幕、仿风格**

一套以 prompt 形式安装到 Claude Code 的视频编辑指南与工具集：粘贴安装提示词后由 Claude 在本机完成部署（约 3 GB），随后支持复制参考视频的风格、剪辑录制素材、去静音与口头语、生成字幕与图形动画、截取长视频精华片段，并导出可导入 Premiere/Resolve 的可编辑层。内含 99 个风格档案（FRAME.md）与 7 个基础风格，依赖 FFmpeg、HyperFrames、Parakeet 与 yt-dlp。指南与工具为 MIT 许可，部分风格需保留来源署名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 粘贴 prompt 即安装，全部在本地运行
- 复制 Instagram/TikTok/YouTube 视频风格并应用到自己的素材
- 99 个风格档案以 FRAME.md 形式描述颜色、字体、字幕、节奏等
- 导出字幕与图层供 Premiere/Resolve 后期编辑

## 适用场景

- 把喜欢的 reel 风格复制到自己的短视频
- 把口播录制自动剪成带字幕和图形的成品
- 从长播客中截取候选精华片段
- 生成草稿后导入 Premiere 手工精修

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Pega un prompt en Claude Code y úsalo como editor de video en tu computadora. Le pasas un reel que te guste y copia 
> L5: El kit es gratis y todo corre en tu computadora. Solo necesitas Claude Code. Funciona en Windows, macOS y Linux.
> L69: El montaje usa FFmpeg y HyperFrames. La transcripción usa Parakeet y los enlaces se bajan con yt-dlp. Para actualiz

## 星数曲线

```mermaid
xychart-beta
    title "FrancoEscob/toolkit-video-ia 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 10
    line [3, 8, 9, 9]
```

2026-12-24 3 → 2026-12-29 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `50e6dd0b750e` · [字段定义](../../DATASET.md)*
