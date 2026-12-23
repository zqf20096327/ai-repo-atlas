# tuff-app/TUFF

⭐ 89 · Swift · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/tuff-app/TUFF) · [官网](https://tuff-app.github.io/) · 个人维护

**在 Apple Silicon Mac 上本地运行大模型的桌面应用**

面向 Mac 的本地 LLM 应用：SwiftUI 界面加自研 Swift/Metal 推理引擎，通过把 MoE 专家权重保留在 SSD、按 token 读取所需专家的方式运行超出内存容量的模型。内置聊天（推理/Markdown/图片与文件附件）、网页与本地文件夹搜索引用、模型基准测试与排行榜、OpenAI 兼容的本地后台 API 服务器和 `tuff` 命令行。仅支持 macOS 15 及以上的 Apple Silicon Mac，应用未公证需手动放行首次打开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 Swift/Metal 引擎，从 SSD 流式读取 MoE 专家，可在 16 GB 内存 Mac 上运行 111 GB 模型
- 提供 OpenAI 兼容的本地后台 API 服务器与 `tuff` 命令行（prompt/bench/serve）
- 可选外部提供商：OpenAI、OpenRouter、Ollama、LM Studio 与 Anthropic Messages API
- 内置基准测试并可分享到排行榜，支持从源码构建

## 适用场景

- 在没有大内存的 MacBook 上运行超过内存容量的大模型
- 给本机 agent 或其他应用提供 OpenAI 兼容的本地推理 API
- 在本机基准测试各模型并对比真实 Mac 上的速度
- 离线聊天并让模型搜索网络或本地文件夹并给出引用

## 场景标签

`聊天机器人` `推理引擎` `模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L15: TUFF runs language models on Apple Silicon Macs. The app is SwiftUI and the
> L60: - **Background API.** A local OpenAI-compatible server for agents and other

## 星数曲线

```mermaid
xychart-beta
    title "tuff-app/TUFF 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 77 --> 90
    line [78, 80, 81, 83, 84, 85, 86, 87, 88, 89, 89]
```

2026-11-24 78 → 2026-12-23 89（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `71bd61927940` · [字段定义](../../DATASET.md)*
