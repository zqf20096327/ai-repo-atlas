# asf0/libstrix

⭐ 29 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/asf0/libstrix) · [官网](https://asf0.dev/libstrix/) · 个人维护

**在 AMD Strix Halo 上加速 vLLM 推理的插件与 Docker 方案**

libstrix 面向 AMD Strix Halo（gfx1151）APU，通过 vLLM general_plugins 机制替换 HIP 内核并提供可选 XDNA2 NPU prefill 路径，无需修改 vLLM 源码；以 docker compose 一条命令将 Qwen、gemma、LFM2.5 等模型以 OpenAI 兼容 API 提供。内核按编译几何校验形状，未覆盖形状回退 vLLM 原路径。提供基准脚本、内存守卫与单元/GPU 一致性测试；源码构建需 ROCm、PyTorch ROCm、CMake、Ninja。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 vllm.general_plugins 插件替换 gfx1151 HIP 内核，不改 vLLM 源码
- 可选 XDNA2 NPU prefill 路径（kernel 7.4+）
- 提供 ghcr.io 镜像与 docker compose recipes，OpenAI 兼容 API
- 内置内存守卫基准脚本与单元/GPU 一致性测试套件

## 适用场景

- 在一台 Strix Halo 机器上本地部署并服务量化 LLM
- 对 vLLM 内核做 A/B 测试与长上下文性能基准
- 自建 OpenAI 兼容的本地推理 API 端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: Under the hood, libstrix swaps gfx1151 HIP kernels and an optional **XDNA2 NPU**
> L96: Installing registers the `strix` `vllm.general_plugins` entry point (active only

## 星数曲线

```mermaid
xychart-beta
    title "asf0/libstrix 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-21"]
    y-axis "stars" 22 --> 30
    line [23, 24, 25, 27, 28, 29, 29]
```

2026-11-22 23 → 2026-12-21 29（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0e6880693e29` · [字段定义](../../DATASET.md)*
