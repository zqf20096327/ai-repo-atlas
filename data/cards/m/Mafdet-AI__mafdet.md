# Mafdet-AI/mafdet

⭐ 82 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Mafdet-AI/mafdet) · 个人维护

**本地 LLM 推理工具：在你打字时预读并预推理，缩短回车后等待**

MAFDET 是本地 LLM 前端与推理加速工具：在你输入时同步维护 KV cache（前缀匹配+增量 prefill），并让 Qwen3 等推理模型边打字边思考，回车后仅补全尾部。提供 GUI 与 TUI 两种应用形态、模型目录下载（含 Hugging Face GGUF）、`mafdet proxy`（OpenAI 兼容代理，接入 Open WebUI）以及给本地模型挂工具的 `mafdet agent`。自动安装匹配硬件的 llama.cpp 构建（CUDA/Vulkan/Metal/CPU）。标注为 prototype 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 打字时增量维护 KV cache，回车后仅处理少量 token
- 思考预跑机制：模型在输入阶段开始推理，文本修改后推理以笔记形式保留
- 自动按硬件安装对应 llama.cpp 构建（CUDA/Vulkan/Metal/CPU）并下载模型
- mafdet proxy 提供 OpenAI 兼容代理，可与 Open WebUI 配合

## 适用场景

- 在 6GB 显存的消费级 GPU 上跑 Qwen3 类推理模型并减少等待
- 把本地模型接入 Open WebUI 等已有聊天前端
- 在 MacBook 上无 GPU 环境运行本地模型

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: MAFDET reads your message while you type it, and **starts thinking about it before you send it**.
> L81: Either way, no PyTorch and no manual downloads: MAFDET asks whether to open the **window** or the **terminal app**,
> L88: The same reading ahead, and thinking ahead with `--think-ahead`, in the chat you already use. `mafdet proxy` starts

## 星数曲线

```mermaid
xychart-beta
    title "Mafdet-AI/mafdet 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-28", "2027-01-01"]
    y-axis "stars" 81 --> 84
    line [82, 83, 82, 82]
```

2026-12-02 82 → 2027-01-01 82（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a322a840ca64` · [字段定义](../../DATASET.md)*
