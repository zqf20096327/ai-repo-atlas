# DA3M0/Cheetah

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/DA3M0/Cheetah) · 个人维护

**本地 LLM 推理引擎：CLI + OpenAI 兼容网关，面向 Agent 与边缘场景**

以 Rust/C 编写的本地语言模型推理引擎，提供聊天 CLI 与 OpenAI 兼容 API 网关（/v1/chat/completions，支持 SSE 流式、工具调用、API key、JSON 结构化输出）。只读 Safetensors 格式，用 cheetah init 将 Hugging Face 模型转换为自描述 prepared 目录；CPU 与 Vulkan 双后端，内置 Ant 分层内存按页管理 VRAM/RAM/Disk 驻留，默认 int8 KV 缓存与 LRU KV 前缀缓存。内置 MCP 双向支持（serve 暴露 /mcp，客户端可挂载 MCP 工具进入 agentic 循环）。不支持 GGUF；预编译二进制为延迟交付项，源码编译是默认路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API：SSE 流式、工具调用、API key、JSON 语法掩码输出
- MCP 双向：serve 内置 MCP server，CLI 可作为 MCP client 运行 agentic 工具循环
- Ant 分层内存：per-tensor VRAM/RAM/Disk 按页驻留控制
- CPU（AVX2/BF16 mmap）与 Vulkan 双后端，含运行时 int8/int4 量化选项

## 适用场景

- 在本地机器上跑 Safetensors 模型聊天
- 为 Agent 提供 OpenAI 兼容的本地推理端点
- 通过 MCP 协议接入外部工具做 agentic 任务
- 低内存/边缘设备上用分层内存控制模型驻留

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Cheetah** is a local language-model CLI and OpenAI-compatible API gateway, written in Rust and C. It runs Safetens
> L11: |🔌 **OpenAI-compatible API**|`/v1/chat/completions` with SSE streaming, tool calls, API keys|
> L12: |🧰 **MCP, both directions**|**Server**: built into `cheetah serve` — the model is exposed at `POST /mcp` for any MC

## 星数曲线

```mermaid
xychart-beta
    title "DA3M0/Cheetah 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-21"]
    y-axis "stars" 17 --> 70
    line [21, 22, 53, 61, 60, 61, 62, 63, 64, 66, 66]
```

2026-11-22 21 → 2026-12-21 66（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `57266bc8005a` · [字段定义](../../DATASET.md)*
