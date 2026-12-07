# chiphoton/MiniMax-H3-Codex-Drama

⭐ 65 · JavaScript · MIT · 推送 2026-11-07 · [GitHub](https://github.com/chiphoton/MiniMax-H3-Codex-Drama) · 个人维护

**Codex 插件：从故事到短剧成片的视频制作流程**

一个面向 Codex 的视频与原生音频生产插件，包含十个 skill：从故事/广告简报/参考素材出发，生成角色设定、场景母版、分镜与关键帧，将每个镜头路由到本地 ComfyUI 的 MiniMax H3 工作流（默认 Turbo LoRA 6 步，可切回 20 步），再用 FFmpeg 完成剪辑、混音、字幕、导出与 QC。项目账本记录提示词、输入哈希、workflow 与产物以支持断点续作。依赖 Node.js/npm、本地 ComfyUI（含模型与节点）、FFmpeg/FFprobe。附三个独立伴侣插件：h3style、privacy、canvas。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十个 skill 覆盖角色/场景设计、分镜、视频生成、剪辑与 QC 全流程
- 默认启用 MiniMax H3 Turbo LoRA（6 步生成），[turbo=false] 保留原 20 步工作流
- 项目账本记录提示词、哈希、prompt_id 与产物，支持断点续作
- 附 privacy 插件：本地 FFmpeg/ExifTool/ImageMagick 的内容盲压缩、切片与元数据清理

## 适用场景

- 把剧本或广告简报制作成多镜头竖屏短剧
- 从本地参考视频提炼可复用的制作风格 profile
- 对单个镜头选择工作流、改写提示词并诊断失败结果
- 对隐私视频做不上传的本地压缩、切片与元数据清理

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L15: MiniMax-H3 Drama is a **Codex-first video and native-audio production plugin**, not just a prompt collection. Codex
> L69: Install Node.js and npm: the plugin launches the pinned `comfyui-mcp@0.49.3` package through `npx`, and its first l
> L134: |🎬|`minimax-h3-drama-producer`|Produce or resume a complete multi-shot video project|

## 星数曲线

```mermaid
xychart-beta
    title "chiphoton/MiniMax-H3-Codex-Drama 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-29", "2026-11-30", "2026-12-07"]
    y-axis "stars" 59 --> 66
    line [61, 60, 61, 62, 63, 64, 65, 65]
```

2026-11-07 61 → 2026-12-07 65（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7d0946621740` · [字段定义](../../DATASET.md)*
