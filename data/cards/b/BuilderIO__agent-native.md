# BuilderIO/agent-native

⭐ 7,889 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/BuilderIO/agent-native) · [官网](https://www.agent-native.com) · 组织维护

**构建人机共用工具的 agentic 应用框架与桌面应用集**

BuilderIO 出品的框架与桌面产品集合：桌面端提供 FigCraft、T3 Code 等应用，用户可通过 Claude 在侧边栏以自然语言修改应用并生成 mod，mod 支持安装、组合与撤销；框架部分（@agent-native/core）供开发者构建人和 agent 使用相同工具与数据的应用。源码编辑功能目前在 Apple silicon Mac 上处于 preview，Windows/Linux 为 waitlist。许可 MIT。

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

- npx 一条命令创建 standalone 模板应用
- mod 机制：安装、组合、独立移除社区修改
- 跨应用 agent：一处指令驱动多个应用协作
- 提供 Explore without AI 的无 AI 体验路径

## 适用场景

- 让 agent 为现有桌面应用添加按钮等界面改动
- 从社区安装他人发布的 mod 定制应用
- 用框架开发人与 agent 共用同一套工具的应用

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L40: The Agent-Native framework lets you build an app where people and agents use the same tools and work on the same da
> L45: npx --yes @agent-native/core@latest create my-agent --standalone --template chat

## 星数曲线

```mermaid
xychart-beta
    title "BuilderIO/agent-native 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 7775 --> 7899
    line [7785, 7793, 7800, 7802, 7808, 7813, 7820, 7829, 7834, 7845, 7851, 7858, 7861, 7866, 7871, 7876, 7875, 7878, 7879, 7882, 7885, 7887, 7886, 7887, 7888, 7889]
```

2026-11-26 7,785 → 2026-12-25 7,889（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c008abdbe802` · [字段定义](../../DATASET.md)*
