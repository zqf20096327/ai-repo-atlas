# mikeoliphant/nam-cpu-trainer

⭐ 23 · C++ · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/mikeoliphant/nam-cpu-trainer) · 个人维护

**本地 CPU/GPU 快速训练神经放大器建模（NAM）模型的单文件工具**

基于 cpugrad 的单可执行文件 Neural Amp Modeler 训练器，外部依赖极少，从吉他放大器录音捕获（input.wav/output.wav）训练出 .nam 模型文件。支持 CPU 与 GPU（Vulkan 1.2，Mac 经 MoltenVK）训练，默认产出 packed A2 模型（3/8 通道打包为一个 .nam，与标准 NAM 训练器格式一致）。附带 GUI 训练界面、模型评分工具 nam-eval、GPU 检查与基准测试命令。提供 Windows/Linux/Mac 预编译二进制，x64 需支持 AVX2 的 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单可执行文件，CPU/GPU 训练，无 Python 依赖
- Vulkan 1.2 GPU 训练（AMD/NVIDIA/Intel/Apple Silicon，Mac 含 MoltenVK）
- 自动 --tune 选优、--gpu-check 检查、patience 提前停止与 stop-file 控制
- 输出与标准 NAM 训练器一致的 packed .nam 模型

## 适用场景

- 在没有 GPU 训练环境的电脑上本地训练吉他放大器 NAM 模型
- 用 RX 6700 等消费级 GPU 快速迭代训练并评估模型质量
- 训练可在不同性能播放器上按档位加载的 packed 模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L4: nam-cpu-trainer is a single-executable neural-amp-modeler trainer with minimal external dependencies.
> L6: It trains on the CPU or GPU using a high-performance, highly portable training implementation based on cpugrad.
> L85: The builds train on the GPU by default, when there's a discrete GPU (a graphics card) whose driver supports Vulkan 

## 星数曲线

```mermaid
xychart-beta
    title "mikeoliphant/nam-cpu-trainer 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-31 23 → 2027-01-01 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `584baf19a816` · [字段定义](../../DATASET.md)*
