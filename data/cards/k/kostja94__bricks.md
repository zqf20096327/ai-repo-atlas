# kostja94/bricks

⭐ 190 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kostja94/bricks) · [官网](https://alignify.co/products/bricks) · 个人维护

**为编码 agent 提供组件构建契约的技能库**

Bricks 是面向编码 agent 的组件层技能包，通过 component-builder、component-inventory、component-auditor、component-cleanup 四个技能入口，让 agent 在编写组件前理解组件的职责、上下文、变体、交互状态与验证要求，并支持组件盘点、语义去重审计与清理。仓库提供 SKILL.md 与 references 文件、机器可读目录 catalog/components.json，通过 npx skills add 安装。不提供固定组件包或统一设计系统，也不负责整站规划与依赖升级。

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

- 四个治理技能入口：构建、盘点、审计、清理
- 机器可读组件目录 catalog/components.json，组件 ID 保持稳定
- 构建流程先读取项目路由、token、框架与响应式约定，再实现并在真实页面中验证
- 与 Pagina 分层：Pagina 管整页契约，Bricks 管单组件与治理

## 适用场景

- 让编码 agent 按现有设计系统在真实页面上下文中构建组件
- 盘点项目页面与组件关系，生成组件系统文档
- 审计语义重复与漂移，执行已确认的重构与无用组件清理

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: Bricks gives coding agents implementation-aware contracts for building and maintaining interface components that bel
> L14: npx skills add kostja94/bricks --skill component-builder

## 星数曲线

```mermaid
xychart-beta
    title "kostja94/bricks 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-15", "2027-01-02"]
    y-axis "stars" 189 --> 193
    line [192, 191, 190, 190]
```

2026-12-04 192 → 2027-01-02 190（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fa903136f37c` · [字段定义](../../DATASET.md)*
