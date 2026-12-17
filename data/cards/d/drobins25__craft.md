# drobins25/craft

⭐ 86 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**Claude Code 插件：以产品问题驱动功能的规划、构建与测试**

Craft 是一个 Claude Code 插件，通过提问确定产品需求并处理技术实现，功能按规划、构建、测试的流程推进。核心机制包括 Write Gate（未批准前 Claude 的 Write/Edit 工具被拦截，代码库只读）、Decision Memory（记录决策）、Taste Engine（将批准的样式固化为 design tokens 并在后续构建中检查）以及 QA 分析自动生成 bug 记录。支持在运行中的页面上打标注实时修改，并提供跨会话的 Notebook 项目记忆。通过 Claude Code 插件市场安装，仅对初始化过的项目生效。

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

- Write Gate：批准前代码库只读，拦截 Claude 的 Write/Edit 工具
- Taste Engine：将批准的改动转为 design tokens，自动约束后续构建
- /craft:annotate 在运行页面上打标注实时预览改动，不写入源码
- Notebook 跨会话记录 ideas/todos/notes，按日期追踪

## 适用场景

- 在浏览器中对运行中的页面打标注并实时看到改动效果
- 让功能开发先经产品提问与规划，批准后再写入代码
- 沉淀设计决策与设计 tokens，保持多个功能的风格一致
- 用 /craft:analyze qa 自动发现页面问题并记录 bug

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L34: claude plugin marketplace add drobins25/craft
> L35: claude plugin install craft@craft

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17"]
    y-axis "stars" 72 --> 87
    line [73, 74, 81, 85, 86, 86]
```

2026-11-18 73 → 2026-12-17 86（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6e2d44255f53` · [字段定义](../../DATASET.md)*
