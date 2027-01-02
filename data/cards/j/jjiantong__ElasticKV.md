# jjiantong/ElasticKV

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/jjiantong/ElasticKV) · [官网](https://arxiv.org/abs/2609.33536) · 组织维护

**面向 LLM 服务的混合保真 KV 缓存运行时**

ElasticKV 是论文的官方实现，一个面向 LLM serving 的混合保真 KV 运行时，构建在 vLLM (0.15.0) 之上。核心机制为：pair-structured KV 布局将紧凑 BASE 状态打包进更少物理块以释放 GPU 容量；双模弹性注意力直接执行混合保真 KV 并保留 TARGET-only 路径；压力感知的保真管理在显存吃紧时降级 KV 块、资源恢复后异步还原。限制：仅支持 decoder-only 模型、FP16、单 GPU 与单节点 TP/内部 DP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 显存压力下以 BASE 保真继续执行、异步恢复 TARGET 保真
- 构建于 vLLM 0.15.0，无需重建其原生扩展，可编辑安装
- 提供 ELASTIC_TRITON_ATTN Triton 注意力后端
- 提供 vllm-baseline/static FP8/all-base 多分支用于对比评测

## 适用场景

- GPU KV 缓存预算受限时继续服务长上下文请求
- 利用 CPU 内存做 KV offloading 缓解显存压力
- 复现论文中的 serving 性能与生成质量评测

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: ElasticKV is a mixed-fidelity KV runtime for LLM serving. The key idea is that **target KV fidelity need not gate ex
> L40: ElasticKV is built on vLLM (0.15.0). Its runtime and Triton attention backend can be installed without rebuilding v
> L185: - NVIDIA CUDA and AMD ROCm platforms with the `ELASTIC_TRITON_ATTN` backend.

## 星数曲线

```mermaid
xychart-beta
    title "jjiantong/ElasticKV 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 6, 7, 7]
```

2026-12-24 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `304bf1588538` · [字段定义](../../DATASET.md)*
