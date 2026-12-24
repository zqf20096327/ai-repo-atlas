# vllm-project/vllm-gr

⭐ 274 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/vllm-project/vllm-gr) · 组织维护 · 中文 README

**面向生成式推荐模型的 vLLM 推理服务扩展框架**

vLLM 的独立扩展，将生成式推荐模型接入 vLLM 推理引擎。推荐模型根据用户交互历史（浏览、点击等）预测其感兴趣的物品，生成按序列似然排序的候选物品 ID（如语义 ID）。实现机制包括：整条 beam search 单次提交引擎、BeamAttn 与 KV 缓存复用、异步调度、设备端 beam 后处理。同一 gr 配置可复用于离线 Python 推理、OpenAI 兼容 HTTP 服务与实验性 gRPC 服务。目前支持自回归生成式推荐模型的推理，支持 OneRec-1.7B；候选集重排功能在规划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整条 beam search 一次提交 EngineCore，单次响应返回排序候选与分数
- BeamAttn 与 KV 缓存复用，结合 vLLM 前缀缓存跳过重复 prefill
- 同一配置支持离线推理、OpenAI 兼容 HTTP 与实验性 gRPC 服务
- 复用 vLLM 平台抽象层，支持 CUDA GPU 与 Ascend NPU

## 适用场景

- 根据用户交互历史生成排序的候选物品 ID 列表
- 以 HTTP 服务形式部署生成式推荐模型
- 在 NVIDIA GPU 或昇腾 NPU 上运行 OneRec-1.7B 推理

## 场景标签

`推荐系统` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L3:  vLLM-GR brings generative recommendation models to vLLM.
> L15: vLLM-GR is an independent extension of vLLM
> L54: - Reuse vLLM's platform abstraction to support CUDA GPUs and Ascend NPUs with

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-gr 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 124 --> 287
    line [137, 173, 192, 203, 213, 222, 228, 230, 237, 239, 242, 248, 249, 250, 252, 254, 256, 257, 264, 265, 267, 268, 271, 274]
```

2026-11-26 137 → 2026-12-24 274（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9ae72257f952` · [字段定义](../../DATASET.md)*
