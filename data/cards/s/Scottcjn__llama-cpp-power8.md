# Scottcjn/llama-cpp-power8

⭐ 123 · C · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Scottcjn/llama-cpp-power8) · [官网](https://rustchain.org) · 个人维护

**为 IBM POWER8 服务器提供 llama.cpp 推理优化补丁集**

针对 IBM POWER8 的 llama.cpp 优化补丁集，包含 vec_perm 非双射折叠内核、PSE 硬件熵、dcbt 缓存预取辅助头文件及 POWER9 路径回退兼容层，另附 VSX 基准测试程序。构建需 Ubuntu 20.04、支持 POWER8 的 GCC 与 CMake 3.14+，可选接入 IBM MASS 数学库。README 声明性能数据来自 IBM S824 实测，同时注明部分早期结果缺少原始输出记录，且折叠内核的对比测量在 POWER9 上完成、未在真实 POWER8 上运行。属于 Proof of Physical AI 栈的推理层组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- vec_perm 折叠内核与精确 VSX top-4 阈值网络（ISA 2.06，POWER8/9 通用）
- POWER9 ISA 3.0 路径，按编译器 _ARCH_PWR9 自动选择并回退到 POWER8 头文件
- 输出与 POWER8 内核位级一致（每核 100 万随机样本校验）
- 附带实验性 POWER10 MMA Q4_K/MXFP4 补丁

## 适用场景

- 在 IBM POWER8 服务器上本地运行 GGUF 格式大模型推理
- 为 POWER8/9/10 架构构建优化的 llama.cpp
- 测量 AltiVec/VSX 向量指令性能

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Run your own models on your own hardware. This provides POWER8-specific optimizations for llama.cpp, enabling effic
> L143: ## Running Inference
> L147: ./bin/llama-cli -m ~/models/llama-7b-q4.gguf -p "Hello world" -n 64

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/llama-cpp-power8 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-18"]
    y-axis "stars" 122 --> 129
    line [128, 126, 125, 124, 123, 124, 124]
```

2026-11-19 128 → 2026-12-18 124（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `790f185c42b5` · [字段定义](../../DATASET.md)*
