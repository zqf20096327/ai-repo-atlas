# peonist-ai/halogen-flash-server

⭐ 1,553 · Shell · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 运行 Qwen3.8 系列的本地推理服务器**

面向单一 GPU（AMD Strix Halo / Ryzen AI Max+ 395）与指定模型家族（Qwen3.8-Flash-Next、Qwen3.8-27B、Flint、Inkling-2-Mini）编写的推理服务器，不经通用运行时；以容器镜像发布，在同一端口暴露 OpenAI 兼容与 Anthropic Messages 两种 API，供 Codex、Claude Code 等客户端与 agent 接入。提供预设性能指标表、投机解码与输出一致性保证、llama.cpp GGUF 直接加载，以及 NPU 小模型支持。部署前提是手工设置 BIOS UMA carve-out 为最小值。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一端口提供 OpenAI 兼容 API 与 Anthropic Messages API
- 支持直接加载 llama.cpp GGUF 文件，无需转换
- 投机解码在 temperature 0 下输出与串行贪心解码字节一致
- 支持 NPU 上运行小模型，并提供 llms.txt 与 AGENTS.md 供 agent 使用

## 适用场景

- 在 Strix Halo 机器上本地运行 Qwen3.8 系列模型
- 为 coding agent 提供长上下文、低首 token 延迟的本地后端
- 用现有 GGUF 权重直接启动服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L64: Since 0.7.0 the engine also opens a **llama.cpp GGUF** of this model directly:
> L89: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|
> L102: podman run --rm -p 8731:8731 \

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1038 --> 1599
    line [1175, 1084, 1262, 1286, 1306, 1316, 1328, 1346, 1355, 1364, 1382, 1390, 1398, 1407, 1412, 1417, 1424, 1461, 1473, 1483, 1493, 1498, 1510, 1532, 1541, 1553]
```

2026-11-02 1,175 → 2026-12-05 1,553（+378）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b98fe73dc98c` · [字段定义](../../DATASET.md)*
