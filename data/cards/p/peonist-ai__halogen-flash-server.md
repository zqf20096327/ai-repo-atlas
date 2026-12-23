# peonist-ai/halogen-flash-server

⭐ 1,676 · Shell · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 本地运行 Qwen 模型的推理服务器**

面向单款 GPU（AMD Ryzen AI Max+ 395 / Strix Halo）的本地 LLM 推理服务器，专门适配 Qwen3.8-Flash-Next、Qwen3.8-27B、Qwen4-35B-A3B 等模型，内核为该 GPU 与模型族手写，不含通用运行时与回退路径。通过同一端口提供 OpenAI 与 Anthropic 两种 API（chat/completions、Messages、Responses），支持长上下文、推测解码、多会话并发、图像输入、LLama.cpp GGUF 直接加载及 NPU 小模型。以容器镜像分发，可用 podman/docker 运行。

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

- 同一端口提供 OpenAI 与 Anthropic 两种 API（含 /v1/responses、Messages API）
- 直接读取 llama.cpp GGUF 文件，无需转换步骤
- 支持推测解码并在温度 0 下输出与串行贪心解码逐字节一致
- 除 Flash-Next 外支持 Qwen3.8-27B、Qwen4-35B-A3B、Flint、Inkling-2-Mini 等检查点

## 适用场景

- 在 AMD Strix Halo 机器上本地运行 Qwen 系列大模型
- 为 coding agent 或 agent harness 提供长上下文本地推理后端
- 用现有 GGUF 权重直接启动服务，不做格式转换
- 通过 NPU 运行小模型任务

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L102: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|
> L115: podman run --rm -p 8731:8731 \

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1392 --> 1701
    line [1417, 1424, 1461, 1473, 1483, 1493, 1498, 1510, 1532, 1541, 1553, 1561, 1569, 1585, 1599, 1608, 1617, 1627, 1634, 1637, 1642, 1650, 1654, 1658, 1664, 1669, 1676]
```

2026-11-24 1,417 → 2026-12-23 1,676（+259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8e1cf4536652` · [字段定义](../../DATASET.md)*
