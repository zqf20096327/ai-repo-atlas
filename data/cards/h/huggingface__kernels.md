# huggingface/kernels

⭐ 819 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/huggingface/kernels) · [官网](https://huggingface.co/docs/kernels/) · 组织维护

**让 Python 库和应用从 Hub 动态加载计算 kernel**

Hugging Face 的 Kernel Hub 客户端工具：通过 `kernels` Python 包从 Hub 直接加载计算 kernel，与 PythonPATH 外路径兼容、同一进程可加载多版本、需覆盖多版本 Python 与 PyTorch 构建配置。kernel 作者可用 kernel-builder 构建，官方维护 kernels-community 一组 kernel。安装需 torch>=2.5 与 CUDA，文档另有提供。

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

- 从 Hub 动态加载 kernel，路径可脱离 PYTHONPATH
- 同一 Python 进程支持加载同一 kernel 的多版本
- kernel-builder 支持 CUDA/CPU/ROCm/Metal/XPU 等 Tier 1 硬件
- 官方维护 kernels-community kernel 集合

## 适用场景

- 为 PyTorch 项目按需加载 Hub 上的推理加速 kernel
- kernel 作者构建并发布可移植的 kernel 包
- 在多版本 CUDA/C++ ABI 环境下复用同一 kernel

## 场景标签

 · 领域:LLM/推理基础设施

## 证据(README 行号)

> L15: The Kernel Hub allows Python libraries and applications to load compute
> L29: - You can load kernels from the Hub using the `kernels` Python package.
> L30: - If you are a kernel author, you can build your kernels with kernel-builder.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/kernels 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 789 --> 821
    line [791, 794, 795, 796, 799, 803, 804, 806, 808, 809, 811, 814, 816, 818, 819, 819]
```

2026-11-24 791 → 2026-12-23 819（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f8f651c9da27` · [字段定义](../../DATASET.md)*
