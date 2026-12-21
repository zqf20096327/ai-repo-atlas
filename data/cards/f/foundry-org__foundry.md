# foundry-org/foundry

⭐ 77 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/foundry-org/foundry) · [官网](https://arxiv.org/abs/2604.06664) · 组织维护

**给 LLM 推理引擎做 CUDA 图落盘持久化，加速冷启动**

Foundry 通过基于模板的上下文物化持久化 CUDA 图状态：拦截 CUDA driver 调用，强制确定性内存布局并自动序列化 kernel 二进制，将图结构连同执行上下文写入归档；加载时预映射 VMM 区间、重建模板图并改写节点参数，跳过 warmup。它以引擎集成形式使用（SGLang 上游适配器、vLLM、TensorRT-LLM 集成目录），提供预构建 wheel 与源码构建两条路径，要求 Linux x86_64、CUDA 12.0+ 与 PyTorch>=2.14；TensorRT-LLM 集成尚未完成端到端验证。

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

- 通过模板物化将 CUDA 图状态序列化到磁盘，加载跳过 warmup
- 以确定性内存布局与 kernel 二进制归档实现 kernel-agnostic 恢复
- 与 SGLang（上游可选依赖 sglang[foundry]）、vLLM、TensorRT-LLM 提供集成
- 提供 PyPI 预构建 wheel（foundry-core），每 CUDA 主版本一个 wheel

## 适用场景

- SGLang 服务通过 --cuda-graph-persistence save/load 缩短冷启动
- vLLM 部署中从磁盘恢复 256 个 CUDA 图
- GPU 推理扩缩容场景下快速拉起新 worker

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: With Foundry, LLM serving engines can directly reload CUDA states from disk and skip the warmup process to start in
> L38: Foundry ships engine integrations under `python/foundry/integration/`. Per-engine setup instructions live under `re
> L142: Foundry is used through an inference engine, not by calling its Python API

## 星数曲线

```mermaid
xychart-beta
    title "foundry-org/foundry 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-21"]
    y-axis "stars" 72 --> 78
    line [73, 74, 75, 77, 77]
```

2026-11-22 73 → 2026-12-21 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `aa5e6c058594` · [字段定义](../../DATASET.md)*
