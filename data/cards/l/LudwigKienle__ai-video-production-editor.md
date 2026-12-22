# LudwigKienle/ai-video-production-editor

⭐ 224 · TypeScript · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/LudwigKienle/ai-video-production-editor) · [官网](https://github.com/LudwigKienle/ai-video-production-editor/releases/latest) · 个人维护

**给电影人与 AI 创作者的本地优先 AI 视频制作工作站**

Electron + React 桌面应用，把脚本→导演处理→分镜→生成拍摄→剪辑→调色→导出的制作流程放进一个本地项目文件夹。用户自带 API key 接入 fal.ai、Replicate、Gemini、xAI、ElevenLabs、Runway 等云端模型，也可通过 ComfyUI/Ollama/LM Studio 本地运行开放权重模型；支持按镜头自动路由模型、3D 预演、无限情绪板、GPU 特效引擎，并可通过 MCP 让 Claude Code/Codex 等外部 agent 控制编辑器。GPL-3.0 核心，项目为普通文件夹，密钥保存在本机。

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

- 脚本到导出的一条制作流水线，含 Studio Agent 可代跑各阶段
- 按镜头选择或 Auto 自动路由到不同图像/视频/音频模型
- 本地运行：开放权重图像/视频模型经 ComfyUI，LLM 经 Ollama/LM Studio
- 全页面 MCP 工具，外部 agent 可截图自查并控制时间线/调色/导出

## 适用场景

- AI 视频短片的分镜生成、连续性检查与重拍队列管理
- 在自己的电脑上离线跑本地模型完成图像与视频生成
- 通过外部 agent 自动化剪辑、调色与导出操作
- 在无限画板上做参考图收集与剧本研究知识图谱

## 场景标签

`图像生成` `视频生成` `知识图谱` · 领域:内容生成

## 证据(README 行号)

> L3:  An open-source, local-first film studio for AI video: script → director → storyboard → filming → edit → color → exp
> L19: workstation**: a macOS-style desktop app (Electron + React) where the script,
> L22: for fal.ai, Replicate, Gemini, xAI, ElevenLabs and Runway; route every shot to

## 星数曲线

```mermaid
xychart-beta
    title "LudwigKienle/ai-video-production-editor 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 189 --> 227
    line [192, 194, 195, 197, 198, 199, 200, 203, 204, 205, 206, 210, 214, 215, 217, 218, 219, 220, 221, 223, 222, 224]
```

2026-11-23 192 → 2026-12-22 224（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `af7db6838da6` · [字段定义](../../DATASET.md)*
