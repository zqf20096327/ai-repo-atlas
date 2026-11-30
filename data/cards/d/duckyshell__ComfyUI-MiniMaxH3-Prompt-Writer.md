# duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer

⭐ 328 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer) · 个人维护

**ComfyUI 扩展：为 MiniMax H3 视频工作流生成提示词**

面向 ComfyUI 用户的提示词撰写工作区：用户输入自然语言创意简报并附加图片/视频/音频参考后，由提示词模型生成符合 MiniMax H3 格式的可编辑提示词，再复制到已有 H3 工作流。产品本身不运行 H3 模型也不排队生成任务。提示词模型支持本地（Ollama、Direct GGUF、外部 llama.cpp）与远程 API（Gemini、OpenAI、OpenRouter、OpenAI 兼容端点）多类后端。提供 ComfyUI 扩展与 Windows 独立版两种分发形式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从创意简报生成可编辑的 H3 格式提示词，支持 Refine 与分块 Sequence 模式
- 本地/远程提示词模型可选：Ollama、Direct GGUF、外部 llama.cpp、API 端点
- 参考媒体管理：最多 9 图/3 视频/3 音频，含裁剪、抽帧与联络表（contact sheet）
- 提供 ComfyUI 扩展（0.4.9）与 Windows 独立版（0.1.11）两种形式

## 适用场景

- 为 MiniMax H3 视频工作流准备结构化提示词
- 在不手写段落标题和时间戳的情况下描述参考媒体的角色
- 通过本地模型在不上传私有媒体的情况下生成提示词

## 场景标签

`提示工程` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: H3 Prompt Writer is a prompt-writing workspace for MiniMax H3 inside ComfyUI. Start with a plain-language Creative B
> L7: It is a ComfyUI UI extension, not a workflow node. It writes prompt text for your existing H3 workflow and helps pre
> L19: - Local and remote prompt models: Ollama, Direct GGUF, External llama.cpp, and APIs.

## 星数曲线

```mermaid
xychart-beta
    title "duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer 星数(近 21 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 275 --> 332
    line [287, 288, 289, 294, 295, 279, 304, 308, 309, 311, 312, 313, 315, 317, 318, 319, 322, 323, 324, 326, 328]
```

2026-10-28 287 → 2026-11-30 328（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d2b326d1d6ed` · [字段定义](../../DATASET.md)*
