# opinionated-systems/markspace

⭐ 20 · Python · NOASSERTION · 推送 2026-11-04 · [GitHub](https://github.com/opinionated-systems/markspace) · [官网](https://opinionated.systems) · 个人维护

**多 agent 编队的环境媒介协调协议，边界处强制安全**

Markspace 是一个面向 LLM agent 编队的协调协议，基于 stigmergy 机制：agent 不直接互发消息，而是在共享环境中留痕。协议定义五种 mark 类型（Intent/Action/Observation/Warning/Need）、三级可见性、三种冲突策略、作用域树冲突消解、带 fencing token 的租约、每 agent 写入预算、信任加权衰减及 78 条形式化性质。安全约束由环境边界的确定性 guard 层强制执行，agent 身份由基础设施提供而非 LLM 控制。附带的 Python 包是用于实验验证这些性质的参考实现，含 921 项单元测试与 525-agent 压力测试。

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

- 环境边界 guard 层强制身份、权限与冲突消解，agent 无绕过路径
- 五种 mark 类型与三种可见性级别、三种冲突策略的作用域树消解
- 带 fencing token 的租约、每 agent 写入预算与信任加权衰减
- 78 条形式化性质，参考实现含 921 项单元测试

## 适用场景

- 协调多个 LLM agent 时防提示注入与越权
- 无中央调度器地组建 agent 流水线
- 需要人工决策升级路径的多 agent 系统
- 敏感场景下按 manifest 将作用域限定在本地方模型上运行

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: Coordination guarantees should hold independent of agent behavior. Markspace is a coordination protocol for agent f
> L17: The protocol defines five mark types, three visibility levels, three conflict policies, conflict resolution across 

## 星数曲线

```mermaid
xychart-beta
    title "opinionated-systems/markspace 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-25 20 → 2026-12-24 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `67872ce7c3fe` · [字段定义](../../DATASET.md)*
