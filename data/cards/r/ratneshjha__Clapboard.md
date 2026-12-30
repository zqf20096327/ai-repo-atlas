# ratneshjha/Clapboard

⭐ 83 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ratneshjha/Clapboard) · 个人维护

**把故事生成分镜、静帧与 AI 视频片段的本地工具**

以 Flask 桌面应用形式运行于本机浏览器：读取用户故事，规划场景节拍与对白（默认印地语），用角色/地点照片保持人物一致性，调用 Qwen-Image、Ideogram 生成静帧，经 ComfyUI 或 fal.ai 的 MiniMax H3 工作流生成视频片段并拼接成片。生成完成度检查、风险评分、字幕 .srt 与 DaVinci Resolve 导出。写作者（LLM）支持 Ollama 离线或云端 API；图像/视频需 ComfyUI 本地运行或付费云服务，作者仅在 Windows 上测试过。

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

- 故事→节拍→对白→静帧→片段→成片的流水线，含 story bible 与场景线程机制
- 写作者可选 Ollama（离线）、llama.cpp/LM Studio 或 OpenAI 兼容 API
- 角色照片与服装计划保持人物与衣着跨场景一致
- 导出 EDL 与镜头清单供 DaVinci Resolve 剪辑

## 适用场景

- 把自己写的故事生成分镜和 AI 视频短片
- 无强力显卡时用云服务按条付费渲染片段
- 为剪辑软件导出片段、EDL 和字幕

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Your story -> beats -> dialogue -> stills -> MiniMax H3 clips (ComfyUI or fal.ai) -> one finished film.
> L21: Clapboard itself is a small app that runs on your computer and opens in your browser. The writer can be Ollama (off
> L14: - **Makes the video clips** with a MiniMax H3 workflow in ComfyUI or on fal.ai (an LTX 2.5 workflow is optional), t

## 星数曲线

```mermaid
xychart-beta
    title "ratneshjha/Clapboard 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 72 --> 84
    line [73, 77, 78, 79, 80, 81, 83]
```

2026-12-21 73 → 2026-12-30 83（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `6b515b295a1e` · [字段定义](../../DATASET.md)*
