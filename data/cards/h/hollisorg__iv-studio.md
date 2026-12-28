# hollisorg/iv-studio

⭐ 219 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hollisorg/iv-studio) · [官网](https://infinitevariance.ai/studio) · 组织维护

**在本地 PC 生成 AI 短片的开源电影工作室**

基于 Electron 的桌面 AI 影片制作应用：为角色赋予固定面孔与声音，跨镜头保持一致，覆盖视频镜头、图片、台词配音、音乐生成与剪辑导出的完整流程。视频生成默认用 MiniMax H3，经本机 ComfyUI 或用户自有的 RunPod/Modal/Comfy Cloud GPU 渲染；提供 22 个模型的统一选择器、按模型的 LoRA 角色管理、渲染队列与导演/剧组流水线。提供 256 个 MCP 工具，可由 Claude Code、Codex 或 Hermes 驱动操作。MIT 许可，Windows/macOS/Linux 提供安装包。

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

- 跨镜头保持角色面孔与声音一致的固定演员机制
- 22 个视频/图片模型的统一选择器，价格先展示后调用
- 256 个 MCP 工具供 Claude Code/Codex/Hermes 驱动
- 本机 ComfyUI 或自有云 GPU 渲染，密钥本机加密存储

## 适用场景

- 在本地制作角色贯穿全片的 AI 短片
- 从分镜到成片自动导演一部商业宣传视频
- 让代码 Agent 通过 MCP 工具代为生成和剪辑镜头
- 无独显时用自有云 GPU 账号按秒计费渲染

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L19: **A free, open-source AI film studio that runs on your own PC.** Give an actor a face and a voice, write their
> L27: - **Recurring actors.** Your characters keep the same face and voice from shot to shot, across a whole film.
> L38: - **Your agent can drive it.** 256 MCP tools, so Claude Code, Codex or Hermes can make, edit and fix things for

## 星数曲线

```mermaid
xychart-beta
    title "hollisorg/iv-studio 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 146 --> 225
    line [152, 156, 159, 170, 172, 174, 175, 180, 183, 185, 186, 189, 193, 196, 203, 204, 208, 213, 214, 215, 218, 219]
```

2026-11-29 152 → 2026-12-28 219（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c0bddf1cb6fe` · [字段定义](../../DATASET.md)*
