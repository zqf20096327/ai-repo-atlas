# microsoft/BCQuality

⭐ 260 · AL · MIT · 推送 2026-12-10 · [GitHub](https://github.com/microsoft/BCQuality) · 组织维护

**为 Business Central 开发 AI 工具提供知识库与技能内容**

仓库内容为知识文章与可复用技能，不含 agent 或 Business Central 扩展，宿主环境提供 agent；可安装为 GitHub Copilot CLI 插件使用，也可通过集成调用或直接阅读知识。提供三种能力：AL 代码审查（返回含位置、严重度、置信度的 findings 报告）、带引用的知识问答、计划指导（预览，只读，不修改计划或代码）。知识分 Microsoft、Community、Custom 三层，由 Entry 路由器准备知识索引并选择技能；定位为补充而非替代编译器、分析器、测试与人工审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 341 篇社区知识文章，覆盖 AL 代码审查与 SCM/Finance、制造、E-Documents 等领域
- al-code-review 审查输出含来源位置、严重度、置信度与指导依据
- al-knowledge 问答返回带引用的 knowledge-response
- Microsoft 广域审查组合 31 个领域审查叶，CI 集成可通过 Entry 直接调用

## 适用场景

- 审查 Business Central AL 代码，捕获 BC 特有的缺陷
- 以带引用的方式咨询 Business Central 开发问题
- 在 AL-Go for GitHub 仓库中自动审查 Pull Request
- 编码前用 al-plan-guidance 为开发计划补充约束与校验考虑

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: BCQuality contains **knowledge and reusable skills**, not agents or a Business
> L170: Knowledge articles cover one concern each. Skills tell an agent how to find

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/BCQuality 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 243 --> 261
    line [244, 247, 249, 250, 251, 253, 255, 258, 260, 260]
```

2026-11-18 244 → 2026-12-17 260（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `1f5da52379c5` · [字段定义](../../DATASET.md)*
