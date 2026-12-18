# hollisorg/iv-studio

⭐ 196 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/hollisorg/iv-studio) · [官网](https://infinitevariance.ai/studio) · 组织维护

**在本机运行的 AI 短片制作工作室：复现角色、生成镜头并可剪辑导出**

基于 Electron 的桌面应用，覆盖短片制作全流程：给角色固定面孔与声音以实现跨镜头一致性，用 MiniMax H3 及 MAGI-2、Seedance 2.5、LTX 2.5 等模型生成视频镜头、图片、台词与音乐，并提供带时间线的编辑器完成修剪、配乐、字幕与导出。渲染可在本地 ComfyUI 完成，也可接入 RunPod、Modal、Comfy Cloud 或用户自己的 fal.ai/Higgsfield/OpenRouter 账户。内置 247 个 MCP 工具，可由 Claude Code、Codex、Hermes 或本地 Ollama 模型驱动操作。Mac 只能在云端渲染。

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

- 复现角色机制：角色面孔与声音跨镜头、跨整部影片保持一致
- 247 个 MCP 工具，Claude Code/Codex/Hermes 可在应用内或外部驱动
- 本地 ComfyUI 渲染或自带云 GPU 账户按秒计费
- 带 Source/Program 监视器的编辑器与 overnight 批量渲染队列

## 适用场景

- 制作角色贯穿多镜头的 AI 短片
- 为产品网页生成带品牌素材的商业短片
- 通过对话让 agent 完成写脚本、生成镜头到粗剪的流程
- 无独立显卡时用云 GPU 账户渲染

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L19: **A free, open-source AI film studio that runs on your own PC.** Give an actor a face and a voice, write their
> L35: - **Your agent can drive it.** 247 MCP tools, so Claude Code, Codex or Hermes can make, edit and fix things for

## 星数曲线

```mermaid
xychart-beta
    title "hollisorg/iv-studio 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18"]
    y-axis "stars" 101 --> 201
    line [109, 111, 112, 115, 116, 121, 122, 124, 125, 152, 156, 159, 170, 172, 174, 175, 180, 183, 185, 186, 189, 193]
```

2026-11-19 109 → 2026-12-18 193（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ba2f52873dcd` · [字段定义](../../DATASET.md)*
