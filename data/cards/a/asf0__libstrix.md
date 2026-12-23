# asf0/libstrix

⭐ 31 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/asf0/libstrix) · [官网](https://asf0.dev/libstrix/) · 个人维护

**为 AMD Strix Halo APU 加速 vLLM 推理的插件与 Docker 方案**

libstrix 是面向 AMD Strix Halo（gfx1151）APU 的 vLLM 推理加速插件：通过 vLLM general_plugins 机制替换 HIP 内核并提供可选 XDNA2 NPU prefill 路径，无需修改 vLLM 源码。以 Docker Compose 一条命令启动 Qwen、gemma、LFM 等模型，暴露 OpenAI 兼容 API。主机需一次性配置 GTT 内存上限与 BIOS，一次运行一个模型；也支持从源码构建（需 ROCm/hipcc、匹配 vLLM 的 PyTorch ROCm、CMake、Ninja）。GPL-3.0-only 许可。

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

- 通过 vLLM general_plugins 插件机制替换 gfx1151 HIP 内核，无需改动 vLLM 源码
- 可选 XDNA2 NPU prefill 路径，覆盖 5 个 NPU 家族的 18 个配方
- Docker Compose 一条命令启动模型，暴露 OpenAI 兼容 API
- 未覆盖的形状自动回落到 vLLM 自带路径，支持 STRIX_ENABLE/DISABLE 做内核 A/B 测试

## 适用场景

- 在 AMD Strix Halo 设备上本地部署大模型推理服务
- 长上下文场景下减少 prefill 等待时间
- 为 vLLM 推理做内核级 A/B 性能对比

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: Under the hood, libstrix swaps gfx1151 HIP kernels and an optional **XDNA2 NPU**
> L100: Installing registers the `strix` `vllm.general_plugins` entry point (active only
> L3: **Fast vLLM on AMD Strix Halo** (Ryzen AI Max, Radeon 8060S, gfx1151).

## 星数曲线

```mermaid
xychart-beta
    title "asf0/libstrix 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-23"]
    y-axis "stars" 23 --> 32
    line [24, 25, 27, 28, 29, 31, 31]
```

2026-11-24 24 → 2026-12-23 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b9978f634ee9` · [字段定义](../../DATASET.md)*
