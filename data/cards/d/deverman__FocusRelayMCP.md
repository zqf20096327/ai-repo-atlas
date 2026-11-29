# deverman/FocusRelayMCP

⭐ 60 · Swift · MIT · 推送 2026-11-26 · [GitHub](https://github.com/deverman/FocusRelayMCP) · 个人维护

**给 OmniFocus 用户的 AI 助手桥：安全读写任务与项目**

原生 Swift 实现的 MCP 服务器与 CLI，运行于 macOS，让 AI 助手通过 OmniFocus 文档化的 Omni Automation API 读取并安全更新任务与项目。支持查找/计数/筛选任务、更新名称/备注/旗标/日期/标签、完成与移动项目、预览变更并回读验证；当前版本仅支持更新既有条目，不支持创建与删除。通过 Homebrew 安装，本地运行、无云服务，依赖 OmniFocus 4 与 Apple silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器 + CLI 双形态，本地运行，不读 OmniFocus 私有数据库
- 写入走稳定 ID，支持预览、逐项结果与保存后验证
- bridge 插件运行于 Omni Automation 上下文，使用文档化 API
- 提供 process_inbox 等引导式工作流，可通过 MCP prompt 或 CLI 获取

## 适用场景

- 让 AI 助手分批处理 OmniFocus 收件箱
- 用自然语言查询旗标任务数量与可用任务
- 通过助手按旗标、日期、项目筛选并更新任务

## 场景标签

 · 领域:个人效率/任务管理工具

## 证据(README 行号)

> L5: FocusRelay is a fast, native Swift MCP server and CLI that helps AI assistants
> L116: FocusRelay runs locally on your Mac. Its Swift server communicates on-device
> L266: MCP lets compatible assistants discover FocusRelay and choose the right action.

## 星数曲线

```mermaid
xychart-beta
    title "deverman/FocusRelayMCP 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-25", "2026-11-29"]
    y-axis "stars" 54 --> 61
    line [56, 57, 58, 55, 58, 59, 60, 60]
```

2026-10-27 56 → 2026-11-29 60（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f21e1be791d0` · [字段定义](../../DATASET.md)*
