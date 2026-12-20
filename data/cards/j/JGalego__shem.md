# JGalego/shem

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/JGalego/shem) · [官网](https://jgalego.github.io/shem) · 个人维护

**把模型、容器和 VM 打包为 OCI 镜像并运行的实验性运行时**

Rust 编写的实验性工具，把宿主机当作 hypervisor：模型镜像可作为 OCI 容器被 docker build/push/run 与 Kubernetes 处理。通过 containerd shim 运行镜像，支持从 Hugging Face、本地目录或 GGUF 导入多种模型检查点，以 OpenAI 兼容 API 提供服务，会话可用 WARM 冻结进镜像层。另含基于 PyTorch 的 RV32IM 神经 vCPU（每前向传播执行一条指令）与 Rust 参考解释器，可启动无 MMU 的 Linux 6.8。README 明示项目为实验性质，CPU 推理速度慢（Qwen3-0.6B 约 7 tokens/s）。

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

- 模型镜像走完整 OCI 生态：docker build/push/run、Kubernetes 镜像卷、OCI registry 推拉
- 兼容 OpenAI chat/completions/embeddings API，含工具调用、logprobs、批处理
- WARM 机制在构建期冻结会话状态，shem replay 在任意机器校验运行回执
- PyTorch 神经 vCPU 每前向传播执行一条 RV32IM 指令，另有 Rust 参考解释器

## 适用场景

- 把模型连同提示词、工具和预热会话打包成镜像分发
- 用 Kubernetes 或 Docker 统一调度模型镜像与其他容器
- 跨机器复现并校验一次模型运行的回执

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: shem treats the host as a hypervisor and a model as the machine. The model supplies a CPU, compiled into its weight
> L24: - **🐳 Docker, 📦 containerd and Kubernetes.** Run images through `io.containerd.shem.v1`, including live model sessi

## 星数曲线

```mermaid
xychart-beta
    title "JGalego/shem 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `66b85927d473` · [字段定义](../../DATASET.md)*
