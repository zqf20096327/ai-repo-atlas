# developerz-ai/spec-lang

⭐ 3 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/developerz-ai/spec-lang) · [官网](https://developerz-ai.github.io/spec-lang/) · 个人维护

**面向编程 Agent 的可执行伪代码语言：写逻辑与测试即验证**

spec-lang 是一种设计中的 DSL：AI（或人）只写逻辑、规则与测试，解释器在内存中立即运行验证，编译器据此生成 Rust/TypeScript/Ruby/C++ 等后端代码，框架与语言被定位为后端。机制包括状态+事件的核心形式、定律与属性测试、模拟时间与种子确定性、错误输出含失败输入与建议编辑。现状为早期设计阶段（2026-11-24）：src/ 中的首个引擎可解析、检查并编译文档中的程序（41 个程序上验证），其余均为设计文档，以 markdown 形式发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一来源同时驱动解释器验证与多后端编译（Rust/TypeScript/Ruby/C++）
- 测试在内存中运行：无数据库、磁盘、网络，模拟时间与固定种子保证确定性
- 错误输出给出失败输入与经检查的建议编辑
- 模型不在构建中：模型写源码，编译过程是确定性的

## 适用场景

- 让编程 Agent 在短循环中先验证业务逻辑再生成软件
- 用同一份逻辑与测试跨多个语言后端构建应用
- 为账务、审批流等含守恒与竞态逻辑的领域写可验证规格

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3:  Executable pseudocode for AIs: testable at once, compilable into real software.
> L226: 3. **Languages are intermediate.** TypeScript, Rust, C++, Swift and SQL are build output, as assembly is to C. Fra
> L235: A prediction from the corpus and the trials; nothing has run.

## 星数曲线

```mermaid
xychart-beta
    title "developerz-ai/spec-lang 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a97509ea2428` · [字段定义](../../DATASET.md)*
