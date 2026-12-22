# miloserdev/numallama

⭐ 21 · C · MIT · 推送 2026-12-18 · [GitHub](https://github.com/miloserdev/numallama) · 个人维护

**面向 Arm 大服务器的 NUMA 感知 CPU LLM 推理引擎**

单翻译单元、无依赖的 C 语言推理引擎，支持 Llama 3.x、Qwen2.5、Qwen3/Qwen3-MoE 与 Qwen3.5/3.8 稠密模型，针对 Ampere Altra/Neoverse N1 等多路 NUMA 机器调优。机制包括 int8/4-bit 权重与 KV cache、权重与缓存跨 socket 切分（mbind）、持续批处理、投机解码、OpenAI 兼容服务器（chat/completions、工具调用、会话持久化）。限制：Linux 专用、自建权重格式不兼容 GGUF，非 SDOT CPU 走未调优的 portable 回退路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多路 NUMA：权重与 KV cache 按 socket 切分，2 socket 声称 +50-85% decode
- OpenAI 兼容服务器：流式、工具调用、持续批处理、会话重启恢复
- int8 KV cache 默认开启（-K f32 还原全精度），量化嵌入表按行按需反量化
- 精确投机解码：prompt lookup 与可选 draft model（-d）

## 适用场景

- 在 Ampere Altra 等多 socket Arm 服务器上做 CPU-only LLM 推理
- 用 OpenAI 客户端接入本地模型服务（chat/completions + 工具调用）
- 以 NUMA-local replica + 路由脚本横向扩展并发会话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L41: - **OpenAI-compatible server** (`-m server`): `/v1/chat/completions` with streaming, tool calls and
> L55: Requirements: Linux, gcc or clang, Python 3 with numpy (only for converting models), and RAM for the
> L105: The files are numallama's own format, not GGUF: they do not work with llama.cpp, Ollama or transformers.

## 星数曲线

```mermaid
xychart-beta
    title "miloserdev/numallama 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 7 --> 22
    line [8, 10, 16, 17, 18, 20, 21, 21]
```

2026-11-23 8 → 2026-12-22 21（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `980152d79b9a` · [字段定义](../../DATASET.md)*
