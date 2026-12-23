# hollisorg/iv-studio

⭐ 208 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hollisorg/iv-studio) · [官网](https://infinitevariance.ai/studio) · 组织维护

**在自己电脑上运行的本地 AI 短片制作工作室**

开源（MIT）桌面应用，围绕可复现角色（固定脸与声音）生成视频镜头、图片、配音与音乐，并内置剪辑器完成修剪、字幕、配乐与导出；默认经本地 ComfyUI 渲染，也可接入用户自己的 Comfy.org、Higgsfield、fal.ai、RunPod、Modal 等云端 GPU。内置 250 余个 MCP 工具，可由 Claude Code、Codex、Hermes 或本地 Ollama 模型驱动完成查资料、渲染、剪辑等操作；付费渲染需用户逐次确认或设消费限额。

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

- 复现角色：同一角色跨镜头保持脸与声音一致
- 250+ MCP 工具，Claude Code/Codex/Hermes/本地 Ollama 均可驱动
- 本地 ComfyUI 渲染，或接入 RunPod/Modal/Comfy Cloud 云 GPU
- 内置剪辑器与导演/剧组流程，从分镜到成片

## 适用场景

- 用固定角色生成一部 AI 短片并直接剪辑导出
- 在本地 ComfyUI 上离线渲染，素材不出本机
- 让 Claude Code 等编程代理代为生成镜头、剪辑与配音
- 用免费本机渲染排过夜批量生成镜头变体

## 场景标签

`编码 Agent` `图像生成` `视频生成` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L19: **A free, open-source AI film studio that runs on your own PC.** Give an actor a face and a voice, write their
> L35: - **Your agent can drive it.** 250 MCP tools, so Claude Code, Codex or Hermes can make, edit and fix things for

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `49c1b33f16c9` · [字段定义](../../DATASET.md)*
