# HPE/torch-hammer

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/HPE/torch-hammer) · 组织维护

**基于 PyTorch 的 CPU/GPU/APU 微基准压测套件**

HPE 开源的便携式 PyTorch 微基准工具，用 9 种内核（GEMM、卷积、FFT、Einsum、稀疏矩阵乘等）压测 CPU、GPU 与 APU，可推送硬件功耗/温度极限并定位慢组件。跨平台自动选择 CUDA、ROCm、Metal(MPS) 或 CPU 后端；提供 Melt 模式（TIM 热循环沉降判定）、低精度格式校验、实时功耗/温度遥测、CSV/JSON/syslog 输出、NUMA 亲和绑定、多 GPU 并行与基线文件性能校验。默认参数面向 80GB+ 显存，小显存需调参或用 --stress-test 自动缩放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种微基准内核覆盖 GEMM、卷积、FFT、稀疏矩阵乘等
- 跨平台后端自动选择：CUDA、ROCm、Metal (MPS)、CPU
- Melt 模式对 GPU TIM 沉降输出 SETTLED/NOT SETTLED 判定
- 实时遥测（功耗/温度/时钟/利用率）与 CSV/JSON/syslog 多种输出

## 适用场景

- 新到货或维修后的 GPU 做烤机与 TIM 沉降判定
- 对比不同硬件平台的 AI/ML 典型算子性能
- 集群巡检中收集功耗温度遥测并按基线校验性能
- 小显存消费级卡上用 --stress-test 自动缩放压测

## 场景标签

 · 领域:系统工具/硬件基准测试

## 证据(README 行号)

> L16: _A portable, PyTorch micro-benchmark suite for stress testing CPUs, GPUs, and APUs_
> L22: Torch Hammer is a benchmarking utility designed to stress test and evaluate the performance of CPUs, GPUs, and APUs
> L33: - **Cross-platform**: CUDA, ROCm, Metal (MPS), CPU – automatically selected.

## 星数曲线

```mermaid
xychart-beta
    title "HPE/torch-hammer 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-19", "2026-12-28", "2026-12-30"]
    y-axis "stars" 17 --> 23
    line [18, 20, 21, 22, 22]
```

2026-12-01 18 → 2026-12-30 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `caec68ed1e57` · [字段定义](../../DATASET.md)*
