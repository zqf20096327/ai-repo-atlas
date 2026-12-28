# LudwigKienle/ai-video-production-editor

⭐ 230 · TypeScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/LudwigKienle/ai-video-production-editor) · [官网](https://github.com/LudwigKienle/ai-video-production-editor/releases/latest) · 个人维护

**给影视创作者的本地优先 AI 视频制作工作站**

Electron + React 桌面应用，把剧本、导演处理、分镜、生成镜头、时间线、调色与导出组织在一个本地项目文件夹内。用户自带 fal.ai、Replicate、Gemini、xAI、ElevenLabs、Runway 等 API key，按镜头选择或自动路由到不同生成模型；提供 DaVinci 风格后期页面、3D 预演、无限画布情绪板、本地 ComfyUI/Ollama 离线生成，以及通过 MCP 让 Claude Code/Codex 控制整个编辑器。GPL-3.0 核心许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 剧本→导演→分镜→拍摄→剪辑→调色→导出的一体化制作流程，Studio Agent 可代为执行阶段
- 按镜头自动或手动路由到不同图像/视频生成模型
- 本地优先：支持 Ollama/LM Studio 本地 LLM 与 ComfyUI 开源权重图像/视频模型
- 每个页面提供 MCP 工具，外部 agent 可截图自查并操控编辑器

## 适用场景

- 用 AI 生成工作流完成从剧本到成片的短片/广告/微短剧制作
- 在本地 GPU 上离线运行开源图像与视频模型生成镜头
- 把分镜参考图转成 3D blockout 做镜头预演
- 让 Claude Code/Codex 通过 MCP 自动操作时间线、调色与导出

## 场景标签

`图像生成` `视频生成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  An open-source, local-first film studio for AI video: script → director → storyboard → filming → edit → color → exp
> L33: |**Best model per shot**|Pick a model, or choose **Auto** and let the studio route people to Nano Banana / GPT Imag

## 星数曲线

```mermaid
xychart-beta
    title "LudwigKienle/ai-video-production-editor 星数(近 24 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 194 --> 233
    line [197, 198, 199, 200, 203, 204, 205, 206, 210, 214, 215, 217, 218, 219, 220, 221, 223, 222, 224, 226, 228, 229, 230, 230]
```

2026-11-29 197 → 2026-12-28 230（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `494f533805ac` · [字段定义](../../DATASET.md)*
