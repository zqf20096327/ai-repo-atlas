# RunanywhereAI/trnrt

⭐ 1,660 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/RunanywhereAI/trnrt) · [官网](https://runanywhere.ai/blog/glm-5-3-flash-trainium2-nki-megakernels) · 组织维护

**面向 AWS Trainium 芯片的开源 LLM 推理引擎，提供 OpenAI 兼容 API**

RunAnywhere 开发的开源推理引擎，在 AWS Trainium2 实例（trn2.48xlarge）上服务大语言模型，以 NKI megakernels 执行 decode、维护设备与主机内存间的 prefix cache，通过单实例提供 OpenAI 兼容 API 与 Anthropic Messages API。首个支持模型为 GLM-5.3-Flash；Qwen3.8-27B、GLM-5.3、DeepSeek-V4.1-Flash 处于实验状态（仅 CPU 验证）。部署需要 Docker、一台编译用 x86_64 主机与一台 Trainium2 服务实例，编译缓存构建需数小时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- NKI megakernels：每层半个融合内核执行 decode（KDA attention、fused DSA、mHC、MoE FFN）
- 1M-token 上下文：稀疏注意力（top 2,048）与线性注意力，固定状态大小
- OpenAI chat/completions/Responses、Anthropic Messages、/generate、/tokenize 多种 API，支持流式、工具调用与结构化输出
- 三种构建（latency/balanced/throughput）按并发用户数自动选择

## 适用场景

- 在 AWS Trainium2 上部署 GLM-5.3-Flash 供 OpenAI 客户端调用
- 运行 coding-agent 会话等长上下文高并发推理负载
- 为支持新模型家族扩展 Neuron SDK 推理能力

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **TrnRT** is an open inference engine for large language models on AWS Trainium. It serves an OpenAI-compatible API
> L77: |**Agent-ready APIs**|OpenAI chat, completions and Responses, the Anthropic Messages API, the native `/generate` an
> L132: |**AWS Trainium2**, `trn2.48xlarge` (16 chips, 2 engines × TP 32, LNC 2)|✅ Supported|

## 星数曲线

```mermaid
xychart-beta
    title "RunanywhereAI/trnrt 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 1828
    line [12, 1015, 1319, 1565, 1584, 1585, 1583, 1586, 1609, 1631, 1638, 1649, 1653, 1658, 1661, 1663, 1662, 1661, 1662, 1660]
```

2026-11-08 12 → 2026-12-04 1,660（+1,648）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `e5a0288d490d` · [字段定义](../../DATASET.md)*
