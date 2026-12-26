# BuilderIO/agent-native

⭐ 7,892 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/BuilderIO/agent-native) · [官网](https://www.agent-native.com) · 组织维护

**让用户通过 agent 对话修改应用行为的应用平台与 React 框架**

一个桌面应用平台与配套框架：用户从 Apps & Mods 安装开源应用，通过在侧边栏对 Claude 描述改动来修改应用界面与功能（如添加导出按钮），改动可在后续项目中保留；社区 mods 是可叠加、可卸载的功能变更。框架部分提供 npx 脚手架，用于构建人与 agent 使用相同工具与数据的应用。源码编辑目前仅支持 Apple silicon Mac 预览，Windows/Linux 为 waitlist，也可选择不连接 AI 账户仅使用 mods。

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

- 通过对话描述即可修改应用 UI 并保留改动
- mods 机制支持组合与独立移除（如 T3 Code 的 Simple Sidebar + Inbox）
- @Claude 跨应用协作：修改一个应用内容并加入另一应用的幻灯片
- npx @agent-native/core 脚手架创建框架项目

## 适用场景

- 把重复的导出设置变成一键按钮
- 为 Excalidraw、T3 Code 等应用安装社区 mods 调整界面
- 构建人和 agent 共用同一套工具的应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L40: The Agent-Native framework lets you build an app where people and agents use the same tools and work on the same da
> L45: npx --yes @agent-native/core@latest create my-agent --standalone --template chat

## 星数曲线

```mermaid
xychart-beta
    title "BuilderIO/agent-native 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7784 --> 7901
    line [7793, 7800, 7802, 7808, 7813, 7820, 7829, 7834, 7845, 7851, 7858, 7861, 7866, 7871, 7876, 7875, 7878, 7879, 7882, 7885, 7887, 7886, 7887, 7888, 7889, 7892]
```

2026-11-27 7,793 → 2026-12-26 7,892（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `b799fd80eaf5` · [字段定义](../../DATASET.md)*
