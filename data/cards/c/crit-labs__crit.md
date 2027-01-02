# crit-labs/crit

⭐ 60 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/crit-labs/crit) · [官网](https://crit-hub.dev) · 组织维护

**在自有 GPU 上为模型构建推理引擎的 agent 工具包**

crit 提供一套由编码 agent 驱动的工具包，用于为指定模型与 GPU 构建推理引擎：内置请求调度、内存管理等基础设施，将来自既有引擎的加速策略整理为带测试的插件条目，并自带在用户机器上构建与调优的 GPU kernel 模板。构建按候选迭代推进，crit-eval 按用户设定的质量预算（perplexity ratio、KL 等）校验产物；多个引擎可经 crit serve 在同一运行时按路由加载。使用方式是向编码 agent 给出提示词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加速策略以插件条目形式提供，含实现代码、测试与消融测量
- GPU kernel 以模板形式在用户机器上按模型形状调优，不做预构建分发
- crit serve 将多个自建引擎置于同一运行时按路由加载
- 质量预算（perplexity ratio、mean KL、p99 KL）与 relaxed/strict 精确度模式可配置

## 适用场景

- 为自有模型在指定 GPU 上构建专属推理引擎
- 在同一服务地址下运行与路由多个自建引擎
- 为长提示 agent 负载选择速度优先的质量模式

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: **`crit` is an agentic toolkit for building an inference engine for your model, on your GPU.**
> L29: Use github.com/crit-labs/crit to build an optimized inference engine for <huggingface_url>.
> L55: > plugins, tuning and settings: `crit serve` runs them all behind one address and loads the one a request names.

## 星数曲线

```mermaid
xychart-beta
    title "crit-labs/crit 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-22", "2026-12-24", "2027-01-02"]
    y-axis "stars" 53 --> 61
    line [54, 55, 57, 56, 57, 58, 59, 60, 60]
```

2026-12-03 54 → 2027-01-02 60（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e6a31729a93c` · [字段定义](../../DATASET.md)*
