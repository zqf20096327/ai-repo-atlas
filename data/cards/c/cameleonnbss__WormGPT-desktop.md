# cameleonnbss/WormGPT-desktop

⭐ 20 · Python · 推送 2026-09-15 · [GitHub](https://github.com/cameleonnbss/WormGPT-desktop) · 个人维护

**Windows 本地离线 AI 桌面应用：聊天、视觉、图像生成、agent 模式**

一个 Windows 桌面应用，在本地运行大语言模型，界面为深红色风格。提供 15 个模型分层（通用、代码、推理、视觉、Dolphin、图像生成），应用内下载后可完全离线使用。支持 attaching 图片的视觉读取、stable-diffusion.cpp 内嵌的本地图像生成、独立流式输出的思考块、可读写文件并执行 shell 命令的 agent 模式（默认关闭，提供 Ask/Auto 两种审批方式），以及在 127.0.0.1 上提供 OpenAI/Anthropic 兼容 API 服务器，也可接入远程 API。发布内容仅含源码与构建说明，exe 需自行用 build.bat 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个模型分层（约 400 MB 至约 36 GB），应用内下载并支持断点续传
- stable-diffusion.cpp 内嵌图像生成，支持 negative prompt、steps 与 CFG
- agent 模式读写编辑文件并运行 shell 命令，Ask/Auto 两种模式
- 本地 OpenAI/Anthropic 兼容 API 服务器（127.0.0.1:1234）与远程 API 接入

## 适用场景

- 在没有网络或不愿上传数据的环境下本地对话
- 本地生成图像并调节采样参数
- 让模型读写本地文件并执行命令完成任务
- 通过本地 API 服务器给其他工具提供模型接口

## 场景标签

`聊天机器人` `图像生成` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L50: WormGPT Desktop runs **large language models locally**, wrapped in a dark/red
> L45: 3. **Chat** — vision, image generation, web search, reasoning and agent mode
> L58: - **agent mode** — the model reads/writes/edits files and runs shell commands,

## 星数曲线

```mermaid
xychart-beta
    title "cameleonnbss/WormGPT-desktop 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 21
    line [4, 10, 11, 12, 11, 12, 14, 15, 16, 17, 18, 20, 20]
```

2026-11-06 4 → 2026-12-29 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `259c20ea0074` · [字段定义](../../DATASET.md)*
