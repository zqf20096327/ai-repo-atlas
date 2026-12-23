# jlt-commons/writ

⭐ 21 · Clojure · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/jlt-commons/writ) · 组织维护

**为 LLM 生成的 Clojure 代码提供可机器检查规约验证的 DSL**

writ 是一个 Clojure 测试依赖形式的规约 DSL：用户（或 agent）先编写机器可检查的规约——公共函数签名、步骤图与定律，writ 在实现代码与规约之间充当检查关卡。检查手段包括源自 Bend 的静态规则、基于 test.check 的属性测试，以及通过重写归纳或符号执行加求解器进行的证明；每份证明由内置检查器重放并校验证书。报告指出违反的规则与最小失败输入。规约可留在测试套件中随每次变更运行。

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

- 规约先行工作流：先写 header/graph/laws，可在实现代码存在前单独检查规约
- 两种行为检查：test.check 属性测试与可重放证明（含求解器证书验证）
- 从源码静态读取各步骤的返回路径与路由，无需框架改造代码
- 能拒绝平凡定律并报告未被规约约束的函数

## 适用场景

- 为 LLM agent 生成的 Clojure 代码建立规约关卡并给出修复建议
- 用性质定律而非测试样例约束函数的语义
- 在测试套件中持续把关每次代码变更是否符合行为图

## 场景标签

 · 领域:开发工具/程序验证

## 证据(README 行号)

> L8: It is built for code an LLM writes. The spec is the intent: what the
> L11: first; then the implementation. writ is the gate
> L35: writ runs on jolt.

## 星数曲线

```mermaid
xychart-beta
    title "jlt-commons/writ 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-23"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 21, 21]
```

2026-11-24 17 → 2026-12-23 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `24a123ebfe39` · [字段定义](../../DATASET.md)*
