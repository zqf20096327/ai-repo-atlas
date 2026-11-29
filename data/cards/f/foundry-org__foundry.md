# foundry-org/foundry

⭐ 77 · C++ · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/foundry-org/foundry) · [官网](https://arxiv.org/abs/2604.06664) · 组织维护

**为 LLM 推理引擎提供 CUDA 图快速冷启动恢复的系统**

Foundry 通过模板式上下文物化将捕获的 CUDA 图及其执行上下文持久化到磁盘：拦截 CUDA driver 调用，强制确定性内存布局并序列化内核二进制，使恢复过程与具体内核无关、无需手写修补规则。LLM 推理引擎（SGLang、vLLM、TensorRT-LLM）可直接从磁盘重载 CUDA 状态、跳过预热，数秒完成启动。通过推理引擎集成使用，提供预编译 wheel，也支持源码编译。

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

- 拦截三类 CUDA driver 调用，序列化 VMM 内存布局、模块 fatbin 与捕获图
- 图按拓扑分组，一个模板图加上按需成员参数重建全部图
- SGLang/vLLM/TensorRT-LLM 引擎集成与验证状态表
- 8×H100 实测恢复 256 张 decode 图约 2-3.5 秒

## 适用场景

- Serving 引擎频繁扩缩容时缩短 GPU 节点冷启动时间
- 弹性调度场景下跳过 vLLM/SGLang 的图捕获预热
- 多 GPU 拓扑（TP/EP）下恢复推理引擎运行状态

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: With Foundry, LLM serving engines can directly reload CUDA states from disk and skip the warmup process to start in
> L38: Foundry ships engine integrations under `foundry/python/foundry/integration/`. Per-engine setup instructions live u
> L152: Foundry is used through an inference engine, not by calling its Python API

## 星数曲线

```mermaid
xychart-beta
    title "foundry-org/foundry 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29"]
    y-axis "stars" 65 --> 78
    line [66, 67, 66, 68, 70, 71, 72, 73, 74, 75, 77, 77]
```

2026-10-27 66 → 2026-11-29 77（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `74e8e3593205` · [字段定义](../../DATASET.md)*
