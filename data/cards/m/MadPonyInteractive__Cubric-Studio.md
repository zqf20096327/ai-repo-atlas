# MadPonyInteractive/Cubric-Studio

⭐ 16 · JavaScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/MadPonyInteractive/Cubric-Studio) · [官网](https://cubric.studio) · 组织维护

**本地运行 ComfyUI 的桌面 AI 图像/视频/音频生成工作台**

基于 ComfyUI 引擎的桌面应用，用户输入提示词或用内置 Agent 对话即可生成图像、视频与音频，无需手动编排节点。内置精选模型与调好的工作流，支持遮罩编辑、放大、视频剪辑、GIF 制作、LoRA 挂载，以及 17 个一站式 Flow。本地生成离线可用，云模型与远程 GPU 需自备 API key 或租用计费。仓库止于 2.1.4（AGPL-3.0），2.2 起转为 Gumroad 付费闭源，本仓库不再维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 ComfyUI 为引擎的免节点桌面生成工作台，一键安装引擎与模型
- 内置 Agent（Cosmo）用自然语言选模型、跑生成、执行 Flows
- 文本/图像到视频生成，部分模型带声音与首末帧引导
- 提供 MCP 接口，可被 Claude 等外部 AI agent 驱动

## 适用场景

- 在自己的电脑上生成图像、视频和配音，不需拼 ComfyUI 节点图
- 用对话式 Agent 完成一整套生成与编辑任务
- GPU 不足时用自有 key 走云模型或租 RunPod GPU 渲染

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L33: Cubric Studio is a desktop workspace for making images, video and sound on your
> L34: own machine. It runs ComfyUI as its engine, with curated models and tuned
> L117: agent runs on your own DeepInfra, OpenRouter or OpenAI key, or free on Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "MadPonyInteractive/Cubric-Studio 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `39a60b8f1362` · [字段定义](../../DATASET.md)*
