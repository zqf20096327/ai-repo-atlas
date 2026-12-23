# ratneshjha/Clapboard

⭐ 78 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ratneshjha/Clapboard) · 个人维护

**把故事文本变成分镜、静帧与 AI 视频片段的本地桌面应用**

基于 Flask 的本地应用，在浏览器中使用，把一个故事拆分为场景（beats）、生成对白（默认印地语，每段约 10 秒）、用 Qwen-Image 2.1/P-H3/Ideogram 生成静帧，再经 ComfyUI 的 MiniMax H3 工作流或 fal.ai 云服务生成视频片段并拼接成片。内置选角照片一致性、服装计划、180 度轴线规则与镜头规划，导出 SRT 字幕和 DaVinci Resolve EDL。写作模型可选 Ollama（离线）、Gemini 或 OpenAI 兼容 API；图形渲染可在本机 ComfyUI 或云端之间混搭，无强显卡时可用云方案。作者仅在 Windows 上测试过。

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

- 故事→beats→对白→静帧→视频片段→成片的完整流水线
- 写作模型支持 Ollama 离线、Gemini 或 NVIDIA/OpenAI 兼容 API
- 本机 ComfyUI（MiniMax H3 工作流）或云端 fal.ai 渲染可选
- 角色照片与服装计划保持跨场景一致性，导出 EDL 供 DaVinci Resolve

## 适用场景

- 在自己的电脑上把小说或剧本转成 AI 分镜短片
- 没有强显卡时用云服务生成视频片段和静帧
- 为角色生成风格一致、服装固定的连环画面
- 导出片段与镜头清单交给剪辑软件继续制作

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Your story -> beats -> dialogue -> stills -> MiniMax H3 clips (ComfyUI or fal.ai) -> one finished film.
> L21: Clapboard itself is a small app that runs on your computer and opens in your browser. The writer can be Ollama (off
> L14: - **Makes the video clips** with a MiniMax H3 workflow in ComfyUI, then joins them into one film.

## 星数曲线

```mermaid
xychart-beta
    title "ratneshjha/Clapboard 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 72 --> 79
    line [73, 77, 78]
```

2026-12-21 73 → 2026-12-23 78（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3d11d38fba25` · [字段定义](../../DATASET.md)*
