# actypedef/ARCQuant

⭐ 35 · Cuda · 推送 2026-11-11 · [GitHub](https://github.com/actypedef/ARCQuant) · 组织维护

**面向 LLM 低比特量化的 NVFP4 残差通道量化框架代码**

ACL 2026 论文 ARCQuant 的开源实现：通过捕获关键通道的量化残差并以增广残差通道形式融合回计算，在 NVFP4 等细粒度量化格式下保持精度，避免传统混合精度分支带来的额外开销。提供 CUDA 内核、vLLM 集成支持、预处理脚本生成 reorder_indices 与 select_num，支持 NVFP4/MXFP4/HiF4/INT4 多种格式与精度评估。需 CUDA 12.8 环境，从源码克隆构建内核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NVFP4/MXFP4/HiF4/INT4 多量化格式支持
- 增广残差通道机制：将关键通道量化残差融合回计算
- 提供 CUDA 内核与 vLLM 集成支持
- 预处理脚本生成 reorder_indices 与 select_num

## 适用场景

- 复现论文中 NVFP4 量化的精度与效率结果
- 对 Mixtral 等模型应用低比特量化并评估精度
- 研究细粒度量化格式下的离群值处理方法

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L8: **ARCQuant** is a high-performance quantization framework for low-bit LLMs that improves accuracy under fine-grained
> L24: - [x] Support vLLM integration.

## 星数曲线

```mermaid
xychart-beta
    title "actypedef/ARCQuant 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-10 35 → 2026-12-09 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4f0a14bd3db1` · [字段定义](../../DATASET.md)*
