# jlt-commons/writ

⭐ 22 · Clojure · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/jlt-commons/writ) · 组织维护

**用规格与证明约束 LLM 生成 Clojure 代码的检查 DSL**

以 Clojure 库形式提供的规格检查 DSL：开发者或 agent 先写机器可检查的意图规格（公共函数签名、行为图、性质定律），实现为普通 Clojure 代码；writ 在两者之间做门禁，通过 test.check 生成的输入运行定律，并通过重写/归纳或符号执行交给求解器进行证明，每个证明由独立检查器复验。产出报告指出被违反的规则、最小失败输入及两侧取值。作为 test 依赖挂在测试类路径上，生产代码不加载它。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规格先行工作流：实现代码存在前即可单独检查规格本身的健全性
- 定律经 test.check 在生成输入上测试，也可经重写/归纳或符号求解得到全输入证明
- 证明由独立小型检查器复验，求解器结果附证书
- 静态规则含纯代码、可证终止的递归、定义顺序等检查

## 适用场景

- 在 LLM agent 写代码的工作流中用规格作为验收门禁
- 用性质定律替代仅覆盖样例的测试套件
- 在代码合入前发现路由与规格图不一致的实现

## 场景标签

`代码生成` `代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: It is built for code an LLM writes. The spec is the intent: what the
> L10: leads where, and what each step means. An agent, or a person, writes it
> L11: first; then the implementation. writ is the gate

## 星数曲线

```mermaid
xychart-beta
    title "jlt-commons/writ 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-10", "2026-12-26", "2026-12-30"]
    y-axis "stars" 17 --> 23
    line [18, 19, 21, 22, 22]
```

2026-12-01 18 → 2026-12-30 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d9e4914d30d7` · [字段定义](../../DATASET.md)*
