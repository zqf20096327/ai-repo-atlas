# Deep-Insight-Labs/seldon-compiler

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Deep-Insight-Labs/seldon-compiler) · [官网](https://seldon-ai.com) · 组织维护

**为开发者把既有 LLM 调用编译成更省钱/更快的等价程序**

面向开发者的 LLM 调用优化工具：把应用中固定的 LLM 调用视为带类型签名的函数，在用户自己的数据上搜索有界实现集合（确定性代码、抽取/分类模型、决策模型、小模型、路由、提示改进），逐个与原调用对比评分，在保留集上确认后输出报告；原调用保留为回退。输出须为结构化 JSON。纯本地运行，无需账号、托管服务或数据库，与 SeldonIO 无关。仅支持 Python 3.12+ 的 Linux/macOS，Windows 不支持，无改进保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在用户自有数据上按训练/开发/保留集评估候选实现
- 候选涵盖确定性代码、抽取/决策模型、小模型、路由与提示改进
- 导出为数据-only 计划，由 seldon-runtime 在应用内执行，原调用作回退
- 提供无需 API key 的离线 demo（本地假模型）与 limits/max_cost_usd 预算上限

## 适用场景

- 把分类、实体抽取等固定 LLM 调用换成成本更低的实现并验证质量
- 在自有数据上衡量模型替换后的成本、延迟与质量权衡
- 在应用内以运行时执行已验证的编译计划并保留原调用回退

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L52: The compiler searches a bounded set of implementations of `f_P`. It runs each one
> L135: Requirements: Python 3.12 or later on Linux or macOS. CI tests Python 3.12 on Linux.
> L156: OpenAI-compatible server such as Ollama or vLLM. Any endpoint that implements OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "Deep-Insight-Labs/seldon-compiler 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-26 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4c69eb124074` · [字段定义](../../DATASET.md)*
