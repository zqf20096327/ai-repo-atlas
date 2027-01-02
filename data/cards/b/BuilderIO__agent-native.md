# BuilderIO/agent-native

⭐ 7,907 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/BuilderIO/agent-native) · [官网](https://www.agent-native.com) · 组织维护

**让人与 agent 共用工具协同操作的桌面应用与框架**

提供可被 agent 修改的桌面应用（如 FigCraft）：用户在侧边栏用自然语言（Claude）描述改动，经源码编辑生成新按钮等功能，改动可预览、保留；改动还能打包为 mod，在 GitHub 分发、独立安装或组合到他人应用副本。同时提供 Agent-Native framework（React/TypeScript），开发者可用 npx 脚手架创建人机共用同一套工具与数据的应用。源码编辑目前限于 Apple silicon Mac 预览版，Windows/Linux 在候补名单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言描述改动并预览生效，改动可跨项目保留
- mod 机制：组合、独立移除、以 ZIP 或 GitHub 分享单个改动
- Agent-Native framework 支持 npx 脚手架创建应用
- 跨应用 agent 场景演示（评论中 @agent 更新海报并加入幻灯片）

## 适用场景

- 重复性导出操作改为一键按钮
- 安装他人发布的 mod 为应用添加功能
- 用框架构建人和 agent 共同操作的应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L40: The Agent-Native framework lets you build an app where people and agents use the same tools and work on the same da
> L45: npx --yes @agent-native/core@latest create my-agent --standalone --template chat

## 星数曲线

```mermaid
xychart-beta
    title "BuilderIO/agent-native 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7822 --> 7914
    line [7829, 7834, 7845, 7851, 7858, 7861, 7866, 7871, 7876, 7875, 7878, 7879, 7882, 7885, 7887, 7886, 7887, 7888, 7889, 7892, 7891, 7896, 7900, 7906, 7907, 7907]
```

2026-12-04 7,829 → 2027-01-02 7,907（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0313c6e688dd` · [字段定义](../../DATASET.md)*
