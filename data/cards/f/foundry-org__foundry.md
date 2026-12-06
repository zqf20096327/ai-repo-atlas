# foundry-org/foundry

⭐ 77 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/foundry-org/foundry) · [官网](https://arxiv.org/abs/2604.06664) · 组织维护

**持久化 CUDA 图状态到磁盘，加速 LLM 推理引擎冷启动**

Foundry 通过基于模板的上下文物化持久化 CUDA 图状态：拦截 CUDA driver 调用，强制确定性内存布局，序列化图的二进制内核；LOAD 时预映射 VMM 区域并按模板重建图，恢复后的图以原生速度回放。供 LLM serving 引擎在启动时跳过 warmup，从磁盘直接加载 CUDA 状态，数秒内启动。已提供 SGLang、vLLM、TensorRT-LLM 引擎集成，其中 SGLang 适配器已进入上游，以 sglang[foundry] 可选依赖形式使用。要求 Linux x86_64、CUDA 12.0+、PyTorch>=2.14；部分引擎的 DP/TP 等配置仍在验证中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拦截 CUDA driver 调用，物化图结构与执行上下文到磁盘
- 按拓扑分组以模板图加按需成员的方式存储与重建 CUDA 图
- 提供 SGLang/vLLM/TensorRT-LLM 引擎集成与各引擎 recipe 文档
- 预编译 wheel 经 PyPI 发布（包名 foundry-core），无需 Boost 等 C++ 运行时依赖

## 适用场景

- SGLang/vLLM 服务扩容或迁移时缩短 CUDA 图 warmup 时间
- 配合 CRIU 做引擎进程的快速恢复
- 需要确定性恢复 CUDA 图状态的 GPU serving 部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Foundry is a system that persists CUDA graph states through *template-based context materialization*. It materialize
> L38: Foundry ships engine integrations under `python/foundry/integration/`. Per-engine setup instructions live under `re
> L142: Foundry is used through an inference engine, not by calling its Python API

## 星数曲线

```mermaid
xychart-beta
    title "foundry-org/foundry 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-06"]
    y-axis "stars" 65 --> 78
    line [66, 68, 70, 71, 72, 73, 74, 75, 77, 77]
```

2026-11-06 66 → 2026-12-06 77（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `628d3fc6745c` · [字段定义](../../DATASET.md)*
