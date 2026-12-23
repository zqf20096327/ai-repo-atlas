# hollisorg/iv-studio

⭐ 208 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hollisorg/iv-studio) · [官网](https://infinitevariance.ai/studio) · 组织维护

**本地运行的 AI 短片工作室：角色一致、镜头生成与剪辑**

Electron 桌面应用，提供从剧本、选角、分镜到粗剪的短片制作流程：重复角色跨镜头保持同一面孔与声音，视频镜头默认由 MiniMax H3 经用户自己的 ComfyUI 或云端 GPU 渲染，另可接入 MAGI-2、Seedance 2.5、LTX 2.5 等模型及 Comfy/Higgsfield/fal.ai/OpenRouter 账号。内置图片、配音、音乐生成与时间线编辑器，支持导出。250 个 MCP 工具使 Claude Code、Codex 或 Hermes 可在应用内外驱动操作，含本机 Whisper 语音输入与 Ollama 本地聊天代理。macOS 渲染走云端；付费操作需逐次确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 重复角色：面孔与声音跨镜头保持一致
- 250 个 MCP 工具，Claude Code/Codex/Hermes 可驱动全部功能
- 本机 ComfyUI 渲染或自有 RunPod/Modal/Comfy Cloud 云 GPU
- 内置编辑器：裁剪、配乐对拍、调色、字幕与导出

## 适用场景

- 在自己的电脑上制作带固定角色的 AI 短片
- 从产品网页生成带品牌素材的商业广告片
- 让 coding agent 通过 MCP 批量生成和剪辑镜头

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L19: **A free, open-source AI film studio that runs on your own PC.** Give an actor a face and a voice, write their
> L35: - **Your agent can drive it.** 250 MCP tools, so Claude Code, Codex or Hermes can make, edit and fix things for
> L119: - **Local AI.** Pick Local AI and the chat runs on a model in your own Ollama, free and on your

## 星数曲线

```mermaid
xychart-beta
    title "hollisorg/iv-studio 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 107 --> 217
    line [116, 121, 122, 124, 125, 152, 156, 159, 170, 172, 174, 175, 180, 183, 185, 186, 189, 193, 196, 203, 204, 208, 208]
```

2026-11-24 116 → 2026-12-23 208（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bf5b4d61dbc6` · [字段定义](../../DATASET.md)*
