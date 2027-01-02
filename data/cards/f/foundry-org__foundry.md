# foundry-org/foundry

⭐ 80 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/foundry-org/foundry) · [官网](https://arxiv.org/abs/2604.06664) · 组织维护

**为 LLM 推理引擎提供 CUDA 图快照持久化与秒级冷启动**

Foundry 通过模板化上下文物化将捕获的 CUDA 图结构及其执行上下文持久化到磁盘：拦截 CUDA 驱动调用强制确定性内存布局，序列化内核二进制，加载时重建驱动侧状态，使服务引擎跳过预热在数秒内启动。以 Python 包 foundry-core 发布，通过 SGLang/vLLM 等推理引擎集成使用；SGLang 适配器已进入上游并以 sglang[foundry] 可选依赖形式提供，vLLM 集成为实验性。要求 Linux x86_64、CUDA 12.0+ 驱动与 torch>=2.14。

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

- 拦截三类 CUDA 驱动调用，SAVE 序列化、LOAD 重建驱动侧状态
- 图模板分组存储：同一拓扑共享模板，成员仅存内核参数
- 已验证引擎集成状态表：SGLang 单卡/DP/TP/EP 全通过，vLLM 实验性
- 提供 CRIU 搭配路径，启动到 /health 时间从约 60 秒降至约 10 秒

## 适用场景

- LLM 服务实例频繁扩缩容时缩短冷启动时间
- SGLang 部署中跳过 CUDA 图捕获预热阶段
- 多 GPU（TP/EP）拓扑下复用已持久化的推理引擎状态

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: With Foundry, LLM serving engines can directly reload CUDA states from disk and skip the warmup process to start in
> L150: Foundry is used through an inference engine, not by calling its Python API
> L40: |Engine|Integration code|Documentation|Setup Instructions|

## 星数曲线

```mermaid
xychart-beta
    title "foundry-org/foundry 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 76 --> 81
    line [77, 79, 80, 80]
```

2026-12-04 77 → 2027-01-02 80（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d4e35d8d14f2` · [字段定义](../../DATASET.md)*
