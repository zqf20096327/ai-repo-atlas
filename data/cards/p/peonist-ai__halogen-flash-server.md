# peonist-ai/halogen-flash-server

⭐ 1,664 · Shell · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上本地运行 Qwen3.8 系列的推理服务器**

面向 AMD Strix Halo（Ryzen AI Max+ 395）单一硬件的本地推理服务器，针对该 GPU 与 Qwen3.8 模型家族逐个编写内核，不含通用运行时与回退路径。单一端口同时提供 OpenAI 兼容 API 与 Anthropic Messages API，供编码 agent 与客户端直接调用。通过 Docker/podman 镜像分发，默认 checkpoint 以 4.16 bpw 量化；温度 0 时输出与串行贪心解码逐字节一致，推测解码在每次发布时验证。运行依赖主机内存并要求设置 BIOS UMA carve-out；另有 Qwen3.8-27B、Qwen4-35B-A3B、GGUF 直读与 NPU 小模型等路径。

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

- 单端口同时提供 OpenAI 兼容 API 与 Anthropic Messages API
- 温度 0 输出与串行贪心解码逐字节一致的推测解码
- 直接读取 llama.cpp GGUF 文件无需转换
- 同一镜像内可切换 Qwen3.8-27B / Qwen4-35B-A3B / NPU 小模型

## 适用场景

- 在一台 AMD Strix Halo 机器上部署本地 LLM 供编码 agent 调用
- 用 OpenAI 兼容端点接入现有客户端与工具链
- 多会话并发的长上下文本地服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L77: Since 0.7.0 the engine also opens a **llama.cpp GGUF** of this model directly:
> L102: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1387 --> 1689
    line [1412, 1417, 1424, 1461, 1473, 1483, 1493, 1498, 1510, 1532, 1541, 1553, 1561, 1569, 1585, 1599, 1608, 1617, 1627, 1634, 1637, 1642, 1650, 1654, 1658, 1664]
```

2026-11-22 1,412 → 2026-12-21 1,664（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4a0c6bfca201` · [字段定义](../../DATASET.md)*
