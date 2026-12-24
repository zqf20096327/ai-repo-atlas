# hollisorg/iv-studio

⭐ 213 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hollisorg/iv-studio) · [官网](https://infinitevariance.ai/studio) · 组织维护

**在本地 PC 运行的开源 AI 影片工作室，含角色一致性与剪辑器**

基于 Electron 的桌面应用（Windows/macOS/Linux 安装包），用于制作短片：为角色固定人脸与声音，跨镜头保持一致（可为每个图片模型配置 LoRA），生成视频镜头、图片、台词与音乐，并内置剪辑器完成剪切、配乐、字幕与导出。视频生成默认经本机 ComfyUI 运行 MiniMax H3 等 22 个模型；无强显卡可接 RunPod/Modal/Comfy Cloud 按秒计费渲染。提供 254 个 MCP 工具，可由 Claude Code、Codex 或 Hermes 驱动，聊天亦支持 Ollama 本地模型。MIT 许可。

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

- 角色跨镜头保持同一人脸与声音，支持按模型配置 LoRA
- 22 个模型统一选择器：7 个视频 + 15 个图片，本地或自有云端账户
- 254 个 MCP 工具，可由 Claude Code/Codex/Hermes 驱动
- 内置剪辑器与导演/剧组流程，从分镜到成片

## 适用场景

- 在本地 PC 上制作角色一致的 AI 短片或音乐视频
- 从网站宣传页生成带品牌素材的商业广告片
- 用 AI agent 自动完成生成、剪辑与修复镜头
- 无强显卡时在自有云 GPU 账户上按秒计费渲染

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L19: **A free, open-source AI film studio that runs on your own PC.** Give an actor a face and a voice, write their
> L38: - **Your agent can drive it.** 254 MCP tools, so Claude Code, Codex or Hermes can make, edit and fix things for
> L41: **Runs on** Windows 10 or 11 (signed installer), Linux and macOS 12 or newer (Macs render in the cloud). Best with 

## 星数曲线

```mermaid
xychart-beta
    title "hollisorg/iv-studio 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 112 --> 222
    line [121, 122, 124, 125, 152, 156, 159, 170, 172, 174, 175, 180, 183, 185, 186, 189, 193, 196, 203, 204, 208, 213]
```

2026-11-25 121 → 2026-12-24 213（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b3c2dba14e45` · [字段定义](../../DATASET.md)*
