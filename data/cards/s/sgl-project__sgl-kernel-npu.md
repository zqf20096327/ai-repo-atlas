# sgl-project/sgl-kernel-npu

⭐ 223 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sgl-project/sgl-kernel-npu) · 组织维护 · 中文 README

**为 SGLang 提供 NPU 算子的推理内核库**

SGLang-Kernel-NPU 为 SGLang 在 NPU 上运行提供推理算子库，覆盖 attention、MoE 路由、归一化与采样，按域从 sgl_kernel_npu.operators 导入公开算子。构建依赖 Linux 上的 CANN 开发工具、CMake≥3.20 与匹配的 PyTorch/torch_npu，按 arch 2201/3510 出 wheel；预编译包发布于 releases 页；另提供 DeepEP 与 Torch Memory Saver 两个独立组件的构建，并保留旧版 kernel 打包路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 attention、MoE 路由、归一化、采样等 NPU 推理算子
- 支持 arch 2201 与 3510 两种目标架构的 wheel 构建
- 预编译包按 NPU/CPU 架构、CANN、PyTorch、Python 版本发布于 releases
- 支持并行构建、ccache 缓存与第三方二进制依赖（--bin_deps）

## 适用场景

- 在 Ascend NPU 上为 SGLang 构建推理算子环境
- 为 MoE 模型构建 DeepEP token dispatch/combine 组件
- 开发者编译单个算子并运行公开 API 测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: SGLang-Kernel-NPU provides NPU inference operators for SGLang, including attention, mixture-of-experts routing, norm
> L9: Use the **repository-root `setup.py`** to build `sgl-kernel-npu`. Start in the repository root on Linux with the CAN

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-kernel-npu 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 205 --> 224
    line [206, 208, 209, 210, 211, 214, 217, 218, 219, 218, 219, 221, 222, 223]
```

2026-12-01 206 → 2026-12-31 223（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3de09ea06363` · [字段定义](../../DATASET.md)*
