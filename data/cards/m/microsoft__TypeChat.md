# microsoft/TypeChat

⭐ 8,777 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/microsoft/TypeChat) · [官网](https://microsoft.github.io/TypeChat/) · 组织维护 · 中文 README

**用类型定义构建自然语言界面的库**

TypeChat 是一个库，供开发者用类型（types）构建自然语言界面：开发者定义表示应用意图的类型后，库负责构造发给 LLM 的 prompt、校验模型响应是否符合 schema，校验失败时通过与语言模型的进一步交互修复输出，并以非 LLM 方式生成实例摘要以确认与用户意图一致。提供 TypeScript/JavaScript npm 包，另可从源码使用 Python、TypeScript、C#/.NET 版本。仓库另记录了一项保持人工在环的半自动化仓库维护实验状态。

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

- 用 schema 工程替代 prompt 工程：定义类型即定义意图
- LLM 响应按 schema 校验，失败时通过进一步模型交互修复
- 以非 LLM 方式生成实例摘要并与用户意图对齐
- 支持 TypeScript/JavaScript、Python、C#/.NET

## 适用场景

- 为应用添加自然语言意图识别接口
- 构建需要结构化 LLM 输出的功能（如购物车、情感分类）
- 约束并校验模型响应的合法性

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: TypeChat is a library that makes it easy to build natural language interfaces using types.
> L13: After defining your types, TypeChat takes care of the rest by:
> L16: 2. Validating the LLM response conforms to the schema. If the validation fails, repair the non-conforming output th

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TypeChat 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 8683 --> 8787
    line [8695, 8694, 8693, 8692, 8691, 8693, 8694, 8693, 8748, 8772, 8779, 8777, 8777]
```

2026-12-04 8,695 → 2027-01-02 8,777（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `57654318d5e4` · [字段定义](../../DATASET.md)*
