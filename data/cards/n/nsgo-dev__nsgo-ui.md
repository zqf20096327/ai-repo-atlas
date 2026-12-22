# nsgo-dev/nsgo-ui

⭐ 6 · Go · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/nsgo-dev/nsgo-ui) · [官网](https://nsgo.dev/ui/) · 组织维护

**为 NSGo 开发者提供无样式 UI 组件与语义 Agent 桥接库**

Vercel UI SDK 的 NSGo 移植版，提供无样式（headless）UI 组件、可组合的交互原语、进程内语义 agent 桥接（agent.Bridge）以及 WAI-ARIA 契约测试辅助工具，完全基于 NSGo 公共 API 构建，零额外运行时依赖。面向使用 NSGo 模块开发的 Go 开发者，通过 go get 安装，要求 Go 1.27+。文档包含组件目录、agent 桥接与契约测试指南，并提供可复制到 AI coding agent 技能目录（如 .claude/skills）的 agent skill 与交互式 playground 示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- headless 无样式 UI 组件与可组合交互原语（pkg/tabs、pkg/dialog、pkg/behavior、pkg/primitive）
- 进程内语义 agent 桥接（pkg/agent），在根组件中安装 agent.Bridge
- WAI-ARIA 契约测试辅助工具（pkg/contract）
- 零额外运行时依赖，附 AI coding agent 技能包与 playground 示例

## 适用场景

- 在 NSGo 应用中组合可访问的 headless UI 组件
- 让 AI coding agent 按约定操作 NSGo UI 代码
- 对组件做 WAI-ARIA 契约测试

## 场景标签

 · 领域:软件开发/UI 组件库

## 证据(README 行号)

> L11:  An NSGo port of Vercel's UI SDK: headless UI components, composable interaction primitives, an in-process semantic
> L23: Install an `agent.Bridge` in your root component, then compose screens from `pkg/nsgoui` wrappers or unstyled headl
> L37: - Agent skill: task router and conventions for AI coding agents, with focused references under `skills/nsgo-ui/refe

## 星数曲线

```mermaid
xychart-beta
    title "nsgo-dev/nsgo-ui 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-19 5 → 2026-12-22 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9935c72aaff4` · [字段定义](../../DATASET.md)*
