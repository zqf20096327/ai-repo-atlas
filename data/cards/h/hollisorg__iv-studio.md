# hollisorg/iv-studio

⭐ 174 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/hollisorg/iv-studio) · [官网](https://infinitevariance.ai/studio) · 组织维护

**在本地 PC 上用 AI 生成短片的桌面工作室，支持循环角色与剪辑**

Infinite Variance 出品的免费桌面应用（Electron），用于在个人电脑上制作短片：为循环角色设定面孔与声音，写镜头、预览、全尺寸渲染，生成图片、歌曲与台词，并在内置编辑器中剪辑导出。渲染由用户自己的 ComfyUI 驱动，也可切换到 RunPod/Modal 云 GPU 或 Comfy Cloud。内置 247 个 MCP 工具，Claude Code、Codex 或 Hermes 可通过聊天控制应用操作；本地语音识别用 Whisper。首次 H3 渲染前需同意携带 MiniMax 使用限制的条款。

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

- 循环角色系统：给角色设定面孔与声音后跨镜头复用
- 聊天集成 Claude Code/Codex/Hermes 与本地 Ollama 模型，247 个 MCP 工具
- 内置 Whisper 语音识别、Stable Audio 3 音效与多模型 LoRA 管理
- 支持本地 ComfyUI、RunPod/Modal 云 GPU 与 Comfy Cloud 多种渲染后端

## 适用场景

- 在自己的电脑上制作带固定演员的 AI 短片
- 用 Claude Code 等编码 agent 通过对话驱动镜头生成与剪辑
- 没有强显卡时按秒计费地在云 GPU 上渲染镜头

## 场景标签

`视频生成` `图像生成` `语音合成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: A free Infinite Variance desktop app for making short films with
> L22: pictures, songs and spoken lines, cut it all together and export. IV Studio drives your own
> L68: - **Local AI.** Pick Local AI and the chat runs on a model in your own Ollama, free and on your

## 星数曲线

```mermaid
xychart-beta
    title "hollisorg/iv-studio 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 96 --> 181
    line [103, 104, 105, 106, 109, 111, 112, 115, 116, 121, 122, 124, 125, 152, 156, 159, 170, 172, 174]
```

2026-11-12 103 → 2026-12-05 174（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `22571f75b017` · [字段定义](../../DATASET.md)*
