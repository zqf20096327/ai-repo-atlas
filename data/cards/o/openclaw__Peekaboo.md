# openclaw/Peekaboo

⭐ 5,584 · Swift · MIT · 推送 2026-12-08 · [GitHub](https://github.com/openclaw/Peekaboo) · [官网](http://www.peekaboo.boo) · 个人维护

**给 AI agent 提供屏幕截图与 macOS UI 自动化工具的 CLI/MCP 服务器**

macOS 上的 CLI 与菜单栏应用，提供屏幕截图、辅助功能（accessibility）检查与原生 UI 自动化能力，核心流程为观察屏幕、从结构化 UI 映射中选择元素、执行点击/输入等操作。内置 agent 可将观察与操作工具组合为自然语言多步任务（需配置模型 provider），并可通过内置 MCP 服务器把同一套工具暴露给 Codex、Claude Code、Cursor 等 MCP 客户端。要求 macOS 15+，屏幕截图需屏幕录制权限，UI 控制需辅助功能权限。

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

- CLI 与菜单栏应用双形态，提供截图、UI 检查与自动化命令
- 通过 MCP 服务器将工具集暴露给 Codex、Claude Code、Cursor 等客户端
- 内置 agent 以自然语言执行多步自动化，需配置模型 provider
- 支持 hosted、compatible、local 三类模型后端的 provider 配置

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端获得截图与 UI 操作能力
- 用自然语言指挥 agent 完成『打开 Safari 并搜索』类多步操作
- 脚本化获取运行中应用的窗口列表与结构化 UI 元素 ID

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Peekaboo is a macOS CLI and menu-bar app for screen capture, accessibility inspection, and native UI automation. Use
> L27: See MCP setup to connect it to Codex, Claude Code, Cursor, or another MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/Peekaboo 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5448 --> 5589
    line [5459, 5466, 5474, 5478, 5483, 5487, 5489, 5496, 5497, 5503, 5508, 5511, 5521, 5536, 5541, 5555, 5556, 5559, 5561, 5569, 5575, 5576, 5578, 5578]
```

2026-11-08 5,459 → 2026-12-08 5,578（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a70502500ec2` · [字段定义](../../DATASET.md)*
