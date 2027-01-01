# sgl-project/sglang-neuron

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/sgl-project/sglang-neuron) · 组织维护

**SGLang 在 AWS Trainium 上运行 LLM 与扩散模型的平台插件**

sglang-neuron 是 SGLang 的平台插件，通过 pyproject.toml 入口点被 SGLang 发现，以 SGLANG_PLATFORM=neuron 选中，使 SGLang 自身的 launcher、调度器与 API 在 NeuronCores 上运行；SGLang 本体不被修改。插件提供设备层、attention 后端、KV 池与分配器、graph runner 及模型实现。当前为公开预览，LLM 运行在 Trn3 实例，扩散模型运行在 trn2.48xlarge。提供 ECR 容器镜像与源码两种部署方式，安装脚本固定 SGLang 至指定 commit。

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

- 以平台插件机制接入 SGLang，SGLang 本体无需修改
- 提供聚合与分离式（prefill/decode 分离）两种服务模式，KV cache 经 NIXL 与 EFA 传输
- graph runner 启动时编译全部 prefill/decode 形状，服务期间不编译
- 默认开启 radix 前缀缓存，提供 neuron-chunk 与 kimi-prompt 两种后端

## 适用场景

- 在 AWS Trainium 实例上用 SGLang 部署 Qwen、GLM、Kimi-K3 等已支持模型
- 跨多节点做分离式 prefill/decode 推理服务
- 在 trn2.48xlarge 上通过 SGLang Diffusion 运行 FLUX、Wan2.2 等扩散模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: sglang-neuron is an SGLang platform plugin for AWS Trainium. It serves large language models (LLMs) and diffusion
> L4: models on NeuronCores through SGLang's own launcher, scheduler and APIs. SGLang itself stays unmodified: it finds th
> L5: plugin through the platform and plugin entry points in `pyproject.toml`, and you select it with `SGLANG_PLATFORM=neu

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-neuron 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2027-01-01"]
    y-axis "stars" 17 --> 29
    line [18, 19, 20, 21, 22, 23, 24, 25, 26, 28]
```

2026-12-02 18 → 2027-01-01 28（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `062e85a11225` · [字段定义](../../DATASET.md)*
