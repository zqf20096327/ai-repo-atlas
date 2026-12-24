# shivankarnitish/paste-agent

⭐ 3 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/shivankarnitish/paste-agent) · 个人维护

**LLM agent 工具调用的推测执行加速库：边思考边预跑工具**

论文 PASTE（arXiv:2603.18897）的开源实现：从 agent 历史 trace 中用 PrefixSpan 挖掘工具调用序列模式，推导参数值映射与概率校验，在 LLM 仍在生成时后台预执行下一个工具调用；预测命中则立即返回结果，未命中经隔离丢弃。仅对显式声明无副作用的工具启用推测，带并发预算与 promotion 机制。以 Python 包提供，单进程、面向 API 式 LLM；GPU 集群调度与容器预热不在实现范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PrefixSpan 模式挖掘 + 符号值映射推断 + 概率校验的四元组模式 (C,T,f,p)
- 推测结果隔离：仅字节一致时交付，误预测对模型不可见
- 仅推测显式声明 side_effect_free=True 的工具，支持按工具策略覆盖与并发预算
- 提供 trace 记录、挖掘、基线对比的基准脚本与 Python 运行时 API

## 适用场景

- 为工具耗时较长的 agent（网络请求、测试套件）降低端到端延迟
- 从自己 agent 的运行轨迹挖掘可推测的调用模式
- 复现或研究论文中的推测工具执行设计

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: waits, thinks again. PASTE borrows speculative execution from CPU design —
> L140: a joint tool/LLM-session scheduler. This implementation targets a single

## 星数曲线

```mermaid
xychart-beta
    title "shivankarnitish/paste-agent 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0c640638f0b9` · [字段定义](../../DATASET.md)*
