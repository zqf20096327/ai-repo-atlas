# peonist-ai/halogen-flash-server

⭐ 1,569 · Shell · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 运行 Qwen 模型的本地推理服务器**

为 AMD Strix Halo 单一硬件编写的本地 LLM 推理服务器，通过一个端口同时提供 OpenAI 兼容 API 与 Anthropic Messages API，面向 agent 长会话场景，README 报告各上下文深度下的 prefill/decode 吞吐与 agent 回合时延。默认服务 Qwen3.8-Flash-Next，同一镜像可运行 Qwen3.8-27B、Qwen4-35B-A3B（含图像输入）、Flint、Inkling-2-Mini 预览，可读取 llama.cpp GGUF 文件而无需转换，并提供量化自有微调（halogen quant）与 NPU 小模型服务。以容器镜像分发，权重从 Hugging Face 下载，需设置 BIOS UMA carve-out。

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

- 一个端口同时提供 OpenAI 兼容 API 与 Anthropic Messages API
- 直接读取 llama.cpp GGUF 检查点，无需转换步骤
- 支持量化自有 Qwen4-35B-A3B / Flash-Next 微调为 halogen 检查点
- 投机解码下输出与串行贪心解码字节一致，每次发布验证

## 适用场景

- 在 Strix Halo 机器上为 coding agent 提供长上下文本地推理后端
- 用 OpenAI/Anthropic 兼容接口接入现有 agent 工具链
- 在单机 128GB 统一内存上服务多会话并发请求

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L75: Since 0.7.0 the engine also opens a **llama.cpp GGUF** of this model directly:
> L100: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1bfaf4b7a47e` · [字段定义](../../DATASET.md)*
