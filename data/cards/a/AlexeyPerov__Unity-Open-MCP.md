# AlexeyPerov/Unity-Open-MCP

⭐ 24 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/AlexeyPerov/Unity-Open-MCP) · 个人维护

**为 Unity 用户提供连接 AI agent 的 MCP 工具集，控制游戏对象与场景**

面向 Unity 开发流程的开源 MCP 实现集合：提供 270+ 类型化工具，供 Claude Code、Cursor 等外部 AI agent 通过 MCP 协议读取与修改 GameObjects、场景、prefab、材质、脚本等资产，并驱动正在运行的 Unity 游戏进行自动化测试（读取屏幕文本、模拟点击拖拽、生成 Markdown 测试报告）。变更按 checkpoint→mutate→validate 流程执行，支持 live/headless/offline 三种运行方式。要求 Unity 2022.3 LTS 及以上与 Node.js 18+。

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

- 270+ 类型化 MCP 工具，覆盖资产编辑、场景操作、测试与诊断
- agent 自动化 playtest：模拟手势、按标签点击、生成含截图与错误的报告
- 变更安全门控：checkpoint→mutate→validate→delta 带回归检查
- 支持 live Editor、headless 与 Unity 关闭时离线读取资产

## 适用场景

- 让 AI agent 辅助编辑 Unity 场景与 prefab
- 对游戏 UI 做自动化冒烟测试并生成报告
- 在 CI 中执行回归门控与基线校验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: Unity Open MCP is one of the broadest open-source MCP implementations for Unity,
> L13: with **270+ typed tools** in a production-oriented automation stack. Safety-gated
> L113: Requires **Unity 2022.3 LTS or newer** and **Node.js 18+** for the MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "AlexeyPerov/Unity-Open-MCP 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 20 --> 25
    line [21, 22, 21, 22, 23, 24, 24]
```

2026-12-02 21 → 2026-12-31 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e7cbf13a42c1` · [字段定义](../../DATASET.md)*
