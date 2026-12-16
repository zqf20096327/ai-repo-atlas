# BuilderIO/agent-native

⭐ 7,878 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/BuilderIO/agent-native) · [官网](https://www.agent-native.com) · 组织维护

**给开发者构建带专用 UI 的 agent 应用的 TypeScript 框架**

开源 TypeScript 框架，用于构建将自主 agent 工作与专用 UI 配对的应用。核心机制是把每个能力定义一次为 action：agent 将其作为工具调用，UI 从代码调用同一实现，二者共享验证、权限、数据与应用状态；同一 action 还通过 HTTP、MCP、A2A 和 CLI 暴露。内置聊天、认证权限、技能记忆、自动化、agent 团队协作，后端支持 PostgreSQL 与本地 PGlite。提供 CLI 脚手架、多个示例应用与 macOS 桌面端；源码编辑功能处于 preview，当前要求 Apple silicon Mac。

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

- 一次定义 action，agent 与 UI 共用同一实现与权限校验
- 同一 action 通过 HTTP、MCP、A2A 与 CLI 暴露
- 内置聊天、认证权限、技能记忆、自动化与 agent 团队
- PostgreSQL 生产后端，PGlite 本地开发

## 适用场景

- 构建 agent 与用户在同一界面协作的知识工作应用
- 让用户通过对话或可视化编辑修改运行中的应用
- 搭建多 agent 团队协作的工作区

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L36: Agent-Native is an open-source TypeScript framework for building agents that pair autonomous work with a purpose-bu
> L71: The agent receives `hello` as a tool. React calls the same function with `useActionQuery("hello", { name: "Alex" })

## 星数曲线

```mermaid
xychart-beta
    title "BuilderIO/agent-native 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 7694 --> 7894
    line [7710, 7716, 7722, 7727, 7730, 7736, 7738, 7750, 7785, 7793, 7800, 7802, 7808, 7813, 7820, 7829, 7834, 7845, 7851, 7858, 7861, 7866, 7871, 7876, 7875, 7878]
```

2026-11-17 7,710 → 2026-12-16 7,878（+168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2c299fafbc6c` · [字段定义](../../DATASET.md)*
