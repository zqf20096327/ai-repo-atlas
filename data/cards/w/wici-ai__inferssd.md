# wici-ai/inferssd

⭐ 1,085 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/wici-ai/inferssd) · [官网](https://wici.ai/wici-infer) · 组织维护 · 中文 README

**从 SSD 流式加载超 RAM/显存 大小 MoE 模型的本地推理引擎**

基于 llama.cpp 构建的本地推理引擎：以标准 GGUF 文件运行大型 MoE 模型，从 SSD 流式读取专家权重，从而在内存或显存不足时运行更大的模型。提供终端 CLI、浏览器 Web UI，以及 OpenAI 和 Anthropic 兼容 API，可接入 Codex、Claude Code 等编码 agent。支持 macOS (Metal)、Windows (CUDA/Vulkan)、Linux (CUDA/ROCm/Vulkan) 与 FreeBSD (Vulkan)，另有 macOS/Windows 桌面应用 WiCi Infer。API 无鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 SSD 流式读取 MoE 专家权重，运行超出 RAM/VRAM 的模型
- 提供 OpenAI 与 Anthropic 兼容 API，可接入编码 agent
- CLI 聊天、Web UI 与本地服务三种使用方式
- 支持 macOS (Metal)、Windows (CUDA/Vulkan)、Linux (CUDA/ROCm/Vulkan)、FreeBSD (Vulkan)

## 适用场景

- 在没有大内存/显存的机器上本地运行超大 MoE 模型
- 在终端或浏览器中与本地模型对话
- 为 Codex/Claude Code 等编码 agent 提供本地模型后端
- 在局域网内通过 0.0.0.0 暴露本地 API 供其他设备调用

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: **Run models larger than your RAM or VRAM.** InferSSD builds on llama.cpp to run large mixture-of-experts (MoE) mod
> L64: On macOS 15 or later on Apple silicon and on Windows 10 or 11 x64, the installer downloads the release's prebuilt m
> L87: With `serve`, open `http://127.0.0.1:8080` in your browser, point an OpenAI-compatible client at `http://127.0.0.1:

## 星数曲线

```mermaid
xychart-beta
    title "wici-ai/inferssd 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1063 --> 1257
    line [1197, 1241, 1187, 1205, 1210, 1212, 1216, 1223, 1233, 1238, 1219, 1224, 1239, 1179, 1181, 1186, 1189, 1173, 1174, 1175, 1179, 1187, 1079, 1080, 1084, 1085, 1085]
```

2026-11-30 1,197 → 2026-12-29 1,085（-112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4044233add37` · [字段定义](../../DATASET.md)*
