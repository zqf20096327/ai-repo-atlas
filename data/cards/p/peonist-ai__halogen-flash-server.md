# peonist-ai/halogen-flash-server

⭐ 1,637 · Shell · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 本地运行 Qwen 系列**

针对单一 GPU（AMD Ryzen AI Max+ 395/Strix Halo）与特定模型家族逐 kernel 编写的本地推理服务器：通过一个端口同时提供 OpenAI 与 Anthropic 兼容 API，附带 NPU 小模型支持。内置投机解码（draft head 与 prompt lookup）并声明输出与贪心解码字节一致；支持多会话并发（KV slots）、/metrics 与 /slots 监控、自有微调量化（halogen quant）、直接读取 llama.cpp GGUF。以容器镜像分发，README 强调仅在唯一硬件上运行。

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

- 单端口同时提供 OpenAI 与 Anthropic 兼容 API
- 投机解码带输出一致性保证（temperature 0 下字节等同贪心解码）
- 直接运行 llama.cpp GGUF 文件，无需转换
- 支持自有微调量化为 halogen checkpoint，NPU 小模型服务

## 适用场景

- 在 Strix Halo 机器上为 coding agent 提供本地长上下文推理
- 用 OpenAI/Anthropic 兼容接口接入 Codex、Claude Code 等客户端
- 同时服务多个会话的本地 LLM 部署（KV slots 配置）

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L39: OpenAI-compatible API you use. Prefill barely decays with depth: 131,072
> L102: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1337 --> 1664
    line [1364, 1382, 1390, 1398, 1407, 1412, 1417, 1424, 1461, 1473, 1483, 1493, 1498, 1510, 1532, 1541, 1553, 1561, 1569, 1585, 1599, 1608, 1617, 1627, 1634, 1637]
```

2026-11-17 1,364 → 2026-12-16 1,637（+273）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `673ad09e4f32` · [字段定义](../../DATASET.md)*
