# RunanywhereAI/trnrt

⭐ 1,658 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/RunanywhereAI/trnrt) · [官网](https://runanywhere.ai/blog/glm-5-3-flash-trainium2-nki-megakernels) · 组织维护

**面向 AWS Trainium 的开源 LLM 推理引擎，提供 OpenAI 兼容 API**

RunAnywhere 开发的开源推理引擎，在 AWS Trainium2（trn2.48xlarge）上运行大语言模型：解码以 NKI megakernels 形式执行，GLM-5.3-Flash 支持 1M-token 上下文，跨设备与主机内存维护前缀缓存，对外提供 OpenAI 兼容的 chat/completions/Responses API 以及 Anthropic Messages API。支持三种构建预设（latency/balanced/throughput），图在 x86_64 主机上离线编译，服务实例仅加载缓存。部署需 Docker 与一台 trn2.48xlarge；Qwen3.8-27B 处于 preview，GLM-5.3 与 DeepSeek-V4.1-Flash 处于 experimental 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NKI megakernels：每层半一个融合解码内核（KDA attention、fused DSA、MoE FFN）
- OpenAI 兼容 API 外加 Anthropic Messages API 与原生 /generate、/tokenize
- 1M-token 上下文与跨 device/host 内存的前缀缓存（FP8 KV 页 radix tree）
- 离线编译：CPU 主机构建全部计算图，服务机默认零编译

## 适用场景

- 在 AWS Trainium2 实例上自托管 GLM-5.3-Flash 推理服务
- 用 OpenAI 客户端接入 Trainium 后端跑 coding-agent 会话回放
- 按并发用户规模选择 latency/balanced/throughput 构建部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **TrnRT** is an open inference engine for large language models on AWS Trainium. It serves an OpenAI-compatible API
> L79: |**Agent-ready APIs**|OpenAI chat, completions and Responses, the Anthropic Messages API, the native `/generate` an
> L136:  Hardware: AWS Trainium2 (trn2.48xlarge, 16 chips, 96 GiB HBM each, Neuron SDK 2.32), supported. Models: GLM-5.3-F

## 星数曲线

```mermaid
xychart-beta
    title "RunanywhereAI/trnrt 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 1828
    line [12, 1015, 1319, 1565, 1584, 1585, 1583, 1586, 1609, 1631, 1638, 1649, 1653, 1658, 1661, 1663, 1662, 1661, 1662, 1660, 1661, 1659, 1658, 1658]
```

2026-11-08 12 → 2026-12-08 1,658（+1,646）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e927a76ee364` · [字段定义](../../DATASET.md)*
