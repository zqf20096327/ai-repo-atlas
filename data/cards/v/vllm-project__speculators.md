# vllm-project/speculators

⭐ 1,026 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/vllm-project/speculators) · [官网](https://docs.vllm.ai/projects/speculators) · 组织维护

**训练、评估与存储投机解码草稿模型并部署到 vLLM 的库**

围绕 vLLM 推理引擎构建的投机解码工具链：训练更小的草稿模型（speculator），由大模型单次前向验证其提议的 token，实现无损降低推理延迟。提供多种训练算法（DSpark、P-EAGLE、DFlash、MTP 微调）、基于 vLLM 的离线训练数据生成、Hugging Face 兼容的标准格式与转换工具；训练产物通过 vllm serve 直接部署，并可配合 GuideLLM 做性能基准测试。支持 MoE 与视觉语言模型的草稿训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多算法草稿模型训练：DSpark、P-EAGLE、DFlash、MTP 微调
- 基于 vLLM 的离线训练数据生成（hidden states 落盘）
- Hugging Face 兼容格式与研究仓库转换工具
- hs_connectors 插件支持多节点在线训练（文件/Mooncake 后端）

## 适用场景

- 为 vLLM 生产推理服务训练并部署投机解码草稿模型
- 将研究仓库中的 EAGLE 类草稿模型转换为标准格式
- 在领域数据上微调 Qwen3-Next 等模型的 MTP 头
- 用 GuideLLM 对部署后的投机解码做基准测试

## 场景标签

`微调` `模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Speculators is a library for training speculative decoding draft models that deploy directly to LLM inference engine
> L42: - **Seamless vLLM Integration:** Built for direct deployment into vLLM, enabling low-latency, production-grade infe

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/speculators 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 955 --> 1032
    line [961, 965, 968, 971, 972, 974, 976, 977, 978, 979, 980, 982, 983, 985, 988, 1008, 1011, 1017, 1020, 1022, 1023, 1025, 1026]
```

2026-11-18 961 → 2026-12-17 1,026（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `fee70bfcc7cc` · [字段定义](../../DATASET.md)*
