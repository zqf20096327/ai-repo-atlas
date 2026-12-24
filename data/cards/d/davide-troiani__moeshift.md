# davide-troiani/moeshift

⭐ 221 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/davide-troiani/moeshift) · 个人维护

**面向 Apple Silicon 的 MoE 模型 SSD 流式推理引擎**

MoEShift 是一个本地推理引擎：按需从 SSD 加载 MoE 模型专家，降低常驻内存占用，并在本地启动 OpenAI 兼容接口（127.0.0.1:8080/v1），供 OpenCode 等客户端接入。首次启动提供向导预设下载 Qwen 系列量化模型，同时支持直接加载其他 GGUF 模型；内存与上下文通过 JSON 配置调整。要求 Apple Silicon Mac 至少 8 GB 内存与 Homebrew，通过 brew 安装。基于 llama.cpp/ggml 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SSD 流式按需加载 MoE 专家，降低峰值内存
- 本地 OpenAI 兼容 API（端口 8080）
- brew 安装与首次启动模型下载向导（三个预设）
- 支持其他 GGUF 模型直接加载

## 适用场景

- 在内存不足的 Mac 上运行大参数 MoE 模型
- 为 OpenCode 等 OpenAI 兼容客户端提供本地模型接口
- 在低内存配置下做本地 LLM 推理测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: MoEShift is an SSD-streaming inference engine for Apple Silicon. It loads model experts on demand, leaving more memo
> L67: starts a localhost server that handles one inference request at a time.
> L75: In OpenCode or another OpenAI-compatible client, set the base URL to

## 星数曲线

```mermaid
xychart-beta
    title "davide-troiani/moeshift 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 122 --> 230
    line [131, 138, 144, 148, 151, 152, 154, 155, 160, 166, 174, 176, 179, 181, 182, 183, 185, 186, 193, 200, 204, 218, 219, 221]
```

2026-11-25 131 → 2026-12-24 221（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1a78c04128cf` · [字段定义](../../DATASET.md)*
