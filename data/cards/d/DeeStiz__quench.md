# DeeStiz/quench

⭐ 8 · C · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/DeeStiz/quench) · 个人维护

**Mac 上运行开源语言模型的本地推理引擎，提供 OpenAI/Anthropic 兼容 API**

在 Apple Silicon Mac 上本地运行开源语言模型（Qwen、Gemma、Nemotron、LFM 等）的推理引擎，用 C23、Metal 4 与 Objective-C 编写。提供终端命令：quench list 查看模型与内存适配、quench run 对话、quench serve 启动本地服务器，以 OpenAI 与 Anthropic 兼容 API 供既有应用接入。支持图片/音视频输入、工具调用、长提示缓存、草稿模型加速与复制草稿。9.5 MB 下载，无需 Python 或 Xcode；语音、图像生成、视频与嵌入需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地服务器提供 OpenAI 与 Anthropic 兼容 API（127.0.0.1:8090）
- 支持草稿模型（draft model）与复制草稿加速生成
- quench check/bench/diagnose 提供内存适配检查、测速与 GPU 诊断
- 以 C23/Metal 4 编写，二进制安装无需 Python 与 Xcode

## 适用场景

- 在 Mac 终端直接与本地模型对话
- 为本地开发工具（OpenCode、Claude Code、Codex、Xcode）提供本地推理后端
- 下载模型前检查其是否适配本机内存
- 对本地模型做基准测速与 GPU 内核诊断

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Quench runs open language models on your Mac: Qwen, Gemma, Nemotron, LFM and others. Ask a question in the terminal,
> L42: Then point any app for the OpenAI API at `http://127.0.0.1:8090/v1`, with the model name `Qwen3.5-4B-4bit`. Apps fo
> L79: Quench is written in C23, Metal 4 and Objective-C.

## 星数曲线

```mermaid
xychart-beta
    title "DeeStiz/quench 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 9
    line [5, 6, 7, 8, 8]
```

2026-12-25 5 → 2027-01-02 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5f386b4f0738` · [字段定义](../../DATASET.md)*
