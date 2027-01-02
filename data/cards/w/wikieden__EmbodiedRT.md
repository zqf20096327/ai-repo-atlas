# wikieden/EmbodiedRT

⭐ 196 · Rust · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/wikieden/EmbodiedRT) · 个人维护 · 中文 README

**面向具身智能的 Rust 推理框架与确定性运行时**

以 Rust 为主的模型无关具身推理框架、确定性运行时与图/内核/精度优化器，覆盖视觉-触觉-KV-动作环零拷贝编排、GPU+NPU 多服务调度、50 Hz RTC 动作执行器与看门狗，以及训练-推理一致性门控。提供对 SmolVLA、π0.5、OpenVLA-OFT、GR00T N1.7、Motus 2.0 等开源 VLA/WAM 的参考适配器；TensorRT/FlashInfer/cuBLAS 等作为可插拔执行后端。默认构建无需 CMake/C++/Python，可在 macOS 与 Linux 离线运行，另提供 Jetson Thor 的 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Rust 运行时：Zero-GIL/Zero-GC/Zero-Malloc，50 Hz 动作队列与 300 ms 看门狗降级
- 训练-推理与 RL 一致性门控（SNR≥30 dB、GRPO/PPO KL<1e-3）
- 覆盖四类具身范式：流动作专家、视频世界动作模型、自回归 VLA、边缘小策略
- 默认构建零 CMake/C++/LLVM/Python，可插拔 CubeCL、cudarc、TensorRT 后端

## 适用场景

- 在 Jetson 等边缘设备上确定性运行 VLA 策略
- 为人形/移动机器人部署低功耗实时推理循环
- 在 RL 后训练中拦截量化或预处理漂移

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: - **What `EmbodiedRT` IS**: A general-purpose, model-agnostic **embodied inference framework, deterministic runtime
> L13: `EmbodiedRT` bridges the gap between cloud LLM serving engines (`vLLM` / `SGLang`), static single-graph compilers (
> L27: 5. **Pure-Rust Default, Pluggable Hardware Backends**

## 星数曲线

```mermaid
xychart-beta
    title "wikieden/EmbodiedRT 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 195 --> 199
    line [197, 198, 197, 196, 196]
```

2026-12-25 197 → 2027-01-02 196（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `362e0938248c` · [字段定义](../../DATASET.md)*
