# dangxingyu/megakernel-zoo

⭐ 74 · Cuda · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/dangxingyu/megakernel-zoo) · [官网](https://dangxingyu.github.io/megakernel/) · 个人维护

**针对特定模型与GPU的 megakernel LLM 解码推理引擎合集**

收集为单一 checkpoint 与单一 GPU 架构构建的 LLM 推理引擎：整个解码步骤以单个持久 CUDA kernel（或设备调度 kernel 循环）运行，编译时固定计算切分、权重布局与内存流量。每个引擎由编码 agent（Claude）在固定评估器下自主优化生成并经审计，仓库内含引擎、OpenAI 兼容服务器 mkserve、评估与基准套件，以及在其他模型/GPU 上复现同类优化的 autoresearch 工具。引擎仅在 logits 与 FP64 参考逐位置匹配后才计时；目前仅支持 H100/B200 上的 9 个模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每引擎绑定一个 checkpoint 与一种 GPU，解码步骤为单个持久 CUDA kernel
- mkserve 提供 OpenAI completions/chat-completions 兼容 API，支持流式与采样
- 评估器要求 logits 匹配 FP64 参考后才计时，runs/ 保留 agent 每次提交的源码、假设与得分
- 附带 autoresearch kit，可在其他模型或 GPU 上复现同类优化流程

## 适用场景

- 在 H100/B200 上以 OpenAI 兼容接口部署特定模型的快速解码服务
- 复现或扩展针对新 checkpoint/GPU 的 megakernel 优化流程
- 对 vLLM/SGLang 等通用引擎做逐模型解码速度基准对比

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: **megakernel-zoo** is a collection of LLM inference engines, each built for exactly one checkpoint on one GPU
> L23: evaluator, and audited afterwards. The repository contains the engines, an OpenAI-compatible server for them, the
> L34: - `mkserve` serves any engine through the OpenAI completions and chat-completions API, with streaming and sampling.

## 星数曲线

```mermaid
xychart-beta
    title "dangxingyu/megakernel-zoo 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-13", "2026-12-14", "2026-12-18"]
    y-axis "stars" 27 --> 78
    line [31, 36, 39, 41, 45, 63, 64, 65, 67, 71, 72, 73, 74, 74]
```

2026-11-20 31 → 2026-12-18 74（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `acbfa1712fbf` · [字段定义](../../DATASET.md)*
