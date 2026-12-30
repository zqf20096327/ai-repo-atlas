# foundry-org/foundry

⭐ 79 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/foundry-org/foundry) · [官网](https://arxiv.org/abs/2604.06664) · 组织维护

**为 LLM 推理引擎提供 CUDA 图磁盘持久化以加速冷启动**

Foundry 通过模板化上下文物化将已捕获的 CUDA 图结构及其执行上下文持久化到磁盘：拦截 CUDA driver 调用，强制确定性内存布局并序列化 kernel 二进制，使 LOAD 时可按图拓扑模板重建状态、无需预热即可数秒内启动。面向 LLM serving 引擎用户，通过 SGLang/vLLM/TensorRT-LLM 的集成使用而非直接调用 API；SGLang 适配已进入上游，vLLM 集成为实验性，TensorRT-LLM 尚未验证。要求 Linux x86_64、CUDA 12.0+ 驱动与 torch>=2.14。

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

- SAVE/LOAD 两阶段：序列化内存布局、模块 fatbin 与图模板归档
- SGLang 适配进入上游（sglang[foundry] 可选依赖），无需 fork
- 图按共享拓扑分组存储，成员仅保存 kernel 参数
- 提供 CRIU 叠加方案进一步缩短启动时间

## 适用场景

- SGLang/vLLM 服务频繁扩缩容时缩短 CUDA 图捕获预热
- 弹性计算场景下快速拉起 LLM 推理实例
- 需要重启后快速恢复推理服务吞吐的运维场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Foundry is a system that persists CUDA graph states through *template-based context materialization*. It materialize
> L10: With Foundry, LLM serving engines can directly reload CUDA states from disk and skip the warmup process to start in
> L38: Foundry ships engine integrations under `python/foundry/integration/`. Per-engine setup instructions live under `re

## 星数曲线

```mermaid
xychart-beta
    title "foundry-org/foundry 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-26", "2026-12-30"]
    y-axis "stars" 76 --> 80
    line [77, 79, 79]
```

2026-12-01 77 → 2026-12-30 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fd4fd31e6f98` · [字段定义](../../DATASET.md)*
