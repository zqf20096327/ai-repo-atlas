# landpai/cwick

⭐ 275 · C · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/landpai/cwick) · [官网](https://www.landpai.cn/?lang=en) · 个人维护 · 中文 README

**在单台 Apple Silicon Mac 上完整运行 13 个大模型检查点的纯 C 推理引擎**

用单个 C11 二进制读取按发布形态保存的完整检查点（不剪枝、不降 top-k、不转换），通过 SSD 流式读取权重，在同一时刻驻留一个模型并热切换，以 OpenAI 兼容 API 提供文本/多模态对话、文生图、文生视频、文生音乐与全双工语音。设计点为 128 GiB 内存的 Apple Silicon，依赖仅为 macOS 系统框架与 clang，支持 Metal 加速，明确不支持 NVIDIA 与 ROCm。项目声明由 AI agent 在测试-基准循环中从零编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 13 个检查点端到端支持：文本/多模态、图像、视频、音乐、语音管线
- 单个 C 二进制，无第三方依赖、无转换步骤、无 Python
- 以 SSD 作为内存层级的一部分，完整检查点可大于物理内存运行
- 提供 OpenAI 兼容 API、内置 Web 控制台与 /v1/metrics 指标

## 适用场景

- 在 Mac 本地以 OpenAI 兼容 API 运行未剪枝的大模型
- 本地文本生成图像、视频与音乐
- 通过 WebSocket 部署全双工语音对话

## 场景标签

`推理引擎` `图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L5: **CWICK runs a complete, never-pruned large model on a single Apple Silicon Mac.**
> L9: checkpoint as published and serves it through an OpenAI-compatible API.
> L65: exception. And **the same resident model answers two ways**: an OpenAI-compatible chat

## 星数曲线

```mermaid
xychart-beta
    title "landpai/cwick 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 260 --> 276
    line [261, 267, 268, 271, 275, 275]
```

2026-12-14 261 → 2026-12-22 275（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e297a7085191` · [字段定义](../../DATASET.md)*
