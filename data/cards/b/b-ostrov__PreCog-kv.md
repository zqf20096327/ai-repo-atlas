# b-ostrov/PreCog-kv

⭐ 6 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/b-ostrov/PreCog-kv) · [官网](https://github.com/b-ostrov/PreCog-kv/blob/main/CHANGELOG.md) · 个人维护

**给小型 sender 模型注入 KV-cache 引导大模型行为与预填充**

PreCogKV 提供 KV-cache 潜空间引导与映射预填充：sender 模型向 receiver 写入临时 KV 槽位以引导工具选择或直接回答，KV Mapper 预测长输入的缓存以减少原生 prefill，Gatekeeper 按置信度选路并分配推理预算。参考实现基于补丁版 llama.cpp 与已发布的 Qwen 权重包，可在单机或集群运行，README 另附引擎移植与权重训练指南。延迟基准在 DGX Spark 上测得。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Steering Projector 写入临时 KV 槽位引导工具选择
- KV Mapper 预测 receiver 缓存以减少原生 prefill
- 提供 v1.3.0 延迟基准（Qwen3.8-122B 加速 2.22×）
- 附引擎移植与 Projector/Mapper 训练指南

## 适用场景

- 在 llama.cpp 上为小-大模型组合降低长输入预填充延迟
- 引导大模型的工具调用行为
- 评估模型间直接 KV 通信的研究复现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: PreCogKV lets a small sender steer a larger receiver's next action or predict its KV cache for a long input. The ref
> L13: The **Steering Projector** writes a small block of temporary KV slots to steer tool selection or direct answering. 
> L32: - **Integrate an engine.** Validate cache insertion, sparse indexes, and cache ownership. The guide covers the llam

## 星数曲线

```mermaid
xychart-beta
    title "b-ostrov/PreCog-kv 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-16 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4094019638f2` · [字段定义](../../DATASET.md)*
