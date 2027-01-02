# peonist-ai/halogen-flash-server

⭐ 1,715 · Shell · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 本地运行 Qwen 系列模型**

面向单块 AMD Strix Halo（Ryzen AI Max+ 395）GPU 专门编写的推理服务器，只支持指定模型家族（Qwen3.8-Flash-Next、Qwen3.8-27B、Qwen4-35B-A3B，另有 Flint 与 Inkling-2-Mini 预览镜像），每个内核针对该 GPU 与模型编写，不含通用回退路径。单端口同时提供 OpenAI 与 Anthropic 兼容 API，支持投机解码的逐字节贪心一致性保证、prompt lookup、LoRA 适配器、64 路并发会话、NPU 小模型与 Loom 多模态程序，并可直接读取 llama.cpp GGUF 文件。通过 Docker/podman 镜像分发，需设置 BIOS UMA carve-out 使用主机内存。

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

- 单端口提供 OpenAI 与 Anthropic 兼容 API（/v1/chat/completions、Messages API、/v1/responses）
- 投机解码保证输出与串行贪心解码逐字节一致，每次发布验证
- 可直接加载 llama.cpp GGUF 文件，无需转换
- 支持 Qwen4-35B-A3B 64 路并发会话、图像输入、LoRA 适配器与 NPU 小模型

## 适用场景

- 在 Strix Halo 机器上为编码 agent 提供长上下文本地推理后端
- 用现有 OpenAI/Anthropic 客户端接入本地 Qwen 模型
- 直接复用已有的 GGUF 权重文件做本地部署
- 单机同时服务多个 agent 会话（KV slots 可配置）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L78: Since 0.7.0 the engine also opens a **llama.cpp GGUF** of this model directly:
> L103: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1524 --> 1732
    line [1541, 1553, 1561, 1569, 1585, 1599, 1608, 1617, 1627, 1634, 1637, 1642, 1650, 1654, 1658, 1664, 1669, 1676, 1682, 1686, 1689, 1692, 1703, 1709, 1715, 1715]
```

2026-12-04 1,541 → 2027-01-02 1,715（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5aec85c3e7d8` · [字段定义](../../DATASET.md)*
