# rulith-dev/rulith-inference

⭐ 60 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/rulith-dev/rulith-inference) · 组织维护

**在单台 AMD Strix Halo 机器上本地运行 125B MoE 模型的桌面推理服务**

面向 Ryzen AI Max+ 395 (Radeon 8060S/gfx1151) 的 Windows 桌面应用与本地服务器，提供 Qwen3.8-Flash-Next（125B MoE）的下载、加载与对话服务；底层为改动 181 个文件的 llama.cpp 补丁版，含专家内核、MTP 投机解码、多会话槽位与显存溢出放系统内存的机制。服务器暴露 OpenAI/Anthropic 兼容 API 供 Codex、Claude Code 等客户端接入。仅支持 Windows 11 与 gfx1151 GPU；安装包内置运行时，源码构建需 ROCm SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 gfx1151 改动 181 个文件的 llama.cpp 补丁引擎，附逐项测量记录
- MTP 投机解码与多会话槽位（8 路）共享长系统提示的显存缓存
- 提供 OpenAI Chat/Responses 与 Anthropic Messages 兼容 API（含流式与工具调用）
- 安装包内置运行时，无需 Python/ROCm/构建工具，支持签名校验的自更新

## 适用场景

- 在 Strix Halo 机器上离线运行 125B MoE 模型对话
- 为 Codex/Claude Code 等编码 agent 提供本地 API 后端
- 多会话 agent 工具共用一条长系统提示并行推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Rulith Inference is a desktop app and a local server for **Qwen3.8-Flash-Next** (125B parameters, 6B active per toke
> L8: client, coding agents included. Underneath is llama.cpp with 181 files changed for this GPU and this model.
> L83: While a model is loaded the server answers at `http://127.0.0.1:8080/v1`: OpenAI's Chat Completions and Responses

## 星数曲线

```mermaid
xychart-beta
    title "rulith-dev/rulith-inference 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29"]
    y-axis "stars" 41 --> 61
    line [45, 47, 48, 42, 53, 54, 55, 56, 57, 59, 60, 60]
```

2026-10-27 45 → 2026-11-29 60（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8a9f7b552400` · [字段定义](../../DATASET.md)*
