# hollisorg/iv-studio

⭐ 175 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/hollisorg/iv-studio) · [官网](https://infinitevariance.ai/studio) · 组织维护

**本地运行的 AI 短片制作桌面应用：角色一致、镜头生成与剪辑**

Infinite Variance 出品的桌面应用（Electron），在个人 PC 上制作短片：为反复出现的角色设定脸与声音，生成镜头、图片、歌曲与台词，并在内置编辑器中剪辑导出。生成通过用户自己的 ComfyUI 或 RunPod/Modal/Comfy Cloud 渲染；1.2 起可接入 Comfy 账户、Higgsfield、fal.ai、OpenRouter 等付费服务。内置 Claude Code/Codex/Hermes 聊天代理与 MCP 工具，本地 Whisper 做语音输入与字幕。需同意 MiniMax H3 使用限制条款。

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

- 提供 Windows/Mac(Apple Silicon/Intel)/Linux(AppImage) 桌面安装包
- 247 个 MCP 工具，可由 Claude Code、Codex、Hermes 驱动；支持本地 Ollama 聊天代理
- 本地 Whisper 语音输入与字幕生成，本地语音识别不出机
- 镜头可渲染在自有 RunPod/Modal/Comfy Cloud 账户，按秒计费

## 适用场景

- 在自己的电脑上制作带反复出现角色的 AI 短片
- 从剧本、分镜到成片由导演代理逐步执导生成
- 给商业片配品牌素材、字幕与配乐
- 让 Claude Code 等代理通过 MCP 代为渲染和剪辑

## 场景标签

`视频生成` `图像生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L19: A free Infinite Variance desktop app for making short films with
> L22: pictures, songs and spoken lines, cut it all together and export. IV Studio drives your own
> L48: **IV Studio 1.1** brings your own Claude Code or Codex into the app as a chat that can make, edit and fix things
> L118: - **Chat.** The **Chat** button in the title bar opens a conversation with your own Claude Code, Codex or Hermes, 

## 星数曲线

```mermaid
xychart-beta
    title "hollisorg/iv-studio 星数(近 20 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 96 --> 182
    line [103, 104, 105, 106, 109, 111, 112, 115, 116, 121, 122, 124, 125, 152, 156, 159, 170, 172, 174, 175]
```

2026-11-12 103 → 2026-12-06 175（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fc6824656426` · [字段定义](../../DATASET.md)*
