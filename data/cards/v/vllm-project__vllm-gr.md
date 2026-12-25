# vllm-project/vllm-gr

⭐ 274 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/vllm-project/vllm-gr) · 组织维护 · 中文 README

**为生成式推荐模型提供 vLLM 高效推理的扩展框架**

vLLM-GR 是 vLLM 的独立扩展，为自回归生成式推荐模型提供推理服务：接收用户交互历史（浏览、点击）作为输入，生成按序列似然排序的候选物品 ID（语义 ID）列表。关键机制包括整条 beam search 一次提交引擎、BeamAttn 与 KV 缓存复用、异步调度、设备端 beam 后处理；同一配置可用于离线 Python 推理、OpenAI 兼容 HTTP 服务与实验性 gRPC 服务，支持模型权重与物品目录独立更新。目前支持的模型为 OneRec-1.7B。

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
- BeamAttn 与 KV 缓存复用，跨请求跳过匹配 prompt 块的 prefill
- 异步调度与设备端 beam 后处理，避免主机往返
- 同一配置支持离线推理、OpenAI 兼容 HTTP 与实验性 gRPC 服务

## 适用场景

- 用 OneRec-1.7B 为用户交互历史生成排序的候选物品 ID
- 通过 OpenAI 兼容 HTTP 接口部署生成式推荐服务
- 在 NVIDIA GPU 或昇腾 NPU 上运行生成式推荐推理
- 在线替换物品目录而无需更换模型权重

## 场景标签

`推荐系统` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L3:  vLLM-GR brings generative recommendation models to vLLM.
> L15: vLLM-GR is an independent extension of vLLM
> L50:  OpenAI-compatible HTTP completions, and experimental gRPC serving.

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-gr 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 124 --> 287
    line [137, 173, 192, 203, 213, 222, 228, 230, 237, 239, 242, 248, 249, 250, 252, 254, 256, 257, 264, 265, 267, 268, 271, 274, 274]
```

2026-11-26 137 → 2026-12-25 274（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6cda59e90639` · [字段定义](../../DATASET.md)*
