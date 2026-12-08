# peonist-ai/halogen-flash-server

⭐ 1,585 · Shell · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 本地服务 Qwen 模型的推理引擎**

面向单一 GPU（AMD Strix Halo / Ryzen AI Max+ 395）与特定模型家族（Qwen3.8 系列）编写的推理服务器，不走通用运行时，每个内核针对该硬件与模型定制。提供 OpenAI 兼容 API 与 Anthropic Messages API，支持投机解码且声明温度 0 时输出与串行贪婪解码字节一致；可直接读取 llama.cpp GGUF 文件，附带 `halogen quant` 将自有微调转为 checkpoint，并支持 NPU 小模型、图像输入与多模型服务。通过 podman/docker 镜像分发，权重从 Hugging Face 下载。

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
- 直接读取 llama.cpp GGUF 文件，无需转换步骤
- 投机解码带逐字节一致性声明，含 draft head 与 prompt lookup 两种起草源
- halogen quant 可将自有微调转换为 calibrate 后的 checkpoint

## 适用场景

- 在 Strix Halo 机器上本地运行 coding agent 的长上下文会话
- 为本地 agent 工具（Codex/Claude Code）提供兼容 API 后端
- 将自有 Qwen 微调量化后本地服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L9: Every kernel is written for this one GPU and this one model family. No
> L102: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|
> L115: podman run --rm -p 8731:8731 \

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1232 --> 1599
    line [1262, 1286, 1306, 1316, 1328, 1346, 1355, 1364, 1382, 1390, 1398, 1407, 1412, 1417, 1424, 1461, 1473, 1483, 1493, 1498, 1510, 1532, 1541, 1553, 1561, 1569, 1569]
```

2026-11-08 1,262 → 2026-12-08 1,569（+307）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `efceb033bb53` · [字段定义](../../DATASET.md)*
