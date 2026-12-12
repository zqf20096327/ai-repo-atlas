# peonist-ai/halogen-flash-server

⭐ 1,608 · Shell · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 本地运行 Qwen 系列模型**

针对 AMD Strix Halo（Ryzen AI Max+ 395）单 GPU 与 Qwen3.8-Flash-Next 模型家族编写的推理服务器，内核为该硬件与模型定制，无通用回退路径；通过一个端口同时提供 OpenAI 兼容 API 与 Anthropic Messages API，服务编码 Agent 长会话场景。同一镜像支持 Qwen3.8-27B、Qwen4-35B-A3B（含图像输入）、llama.cpp GGUF 直接运行及 Flint、Inkling-2-Mini 预览镜像；支持投机解码输出一致性保证、量化自有微调、/metrics 与 /slots 监控，以 Docker/Podman 镜像分发，权重从 Hugging Face 下载，要求设置 BIOS UMA carve-out。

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
- 直接读取 llama.cpp GGUF 文件，无需转换
- 支持量化自有 Qwen 微调为 halogen 检查点（halogen quant）
- 投机解码在 temperature 0 下输出与串行贪心解码逐字节一致

## 适用场景

- 在 Strix Halo 机器上本地运行 Qwen 模型驱动编码 Agent
- 用 Claude Code 或 Codex 等客户端接入本地推理服务
- 在本地跑多个并发会话的长上下文推理

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L39: OpenAI-compatible API you use. Prefill barely decays with depth: 131,072
> L102: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1300 --> 1636
    line [1328, 1346, 1355, 1364, 1382, 1390, 1398, 1407, 1412, 1417, 1424, 1461, 1473, 1483, 1493, 1498, 1510, 1532, 1541, 1553, 1561, 1569, 1585, 1599, 1608]
```

2026-11-13 1,328 → 2026-12-12 1,608（+280）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d622267f1cd6` · [字段定义](../../DATASET.md)*
