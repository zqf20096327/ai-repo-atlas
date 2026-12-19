# peonist-ai/halogen-flash-server

⭐ 1,658 · Shell · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 本地运行 Qwen3.8 模型的推理服务器**

针对 AMD Ryzen AI Max+ 395（Strix Halo）单一硬件与 Qwen3.8 模型家族编写的本地推理服务器：内核为该 GPU 与模型专门实现，无通用运行时层；通过一个端口同时提供 OpenAI 兼容 API 与 Anthropic Messages API，面向 coding agent 场景优化长上下文会话的首 token 延迟。支持投机解码并声明输出与串行贪心解码字节一致；同镜像可直接读取 GGUF 权重，并附带 NPU 小模型服务。通过 Docker/podman 镜像分发，要求将 BIOS 显存 carve-out 设为最小以使用主机内存。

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

- 单一端口同时提供 OpenAI 兼容 API 与 Anthropic Messages API
- 针对 AMD Strix Halo 与 Qwen3.8 模型家族逐一编写的内核，无通用回退路径
- 投机解码声明输出与串行贪心解码字节一致，且每个版本验证
- 支持直接读取 llama.cpp GGUF 权重，无需转换步骤

## 适用场景

- 在 Strix Halo 设备上为 coding agent 提供长上下文本地推理服务
- 用已有的 GGUF 权重在该硬件上运行同一模型
- 为需要 OpenAI 或 Anthropic API 接口的客户端提供本地后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L39: OpenAI-compatible API you use. Prefill barely decays with depth: 131,072
> L102: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1373 --> 1679
    line [1398, 1407, 1412, 1417, 1424, 1461, 1473, 1483, 1493, 1498, 1510, 1532, 1541, 1553, 1561, 1569, 1585, 1599, 1608, 1617, 1627, 1634, 1637, 1642, 1650, 1654]
```

2026-11-20 1,398 → 2026-12-19 1,654（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c2e5d2034720` · [字段定义](../../DATASET.md)*
