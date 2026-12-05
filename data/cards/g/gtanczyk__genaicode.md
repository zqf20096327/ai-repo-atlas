# gtanczyk/genaicode

⭐ 66 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/gtanczyk/genaicode) · [官网](https://grzegorz.tanczyk.pl/genaicode/) · 个人维护

**在已有账号登录下统一运行多家编码 Agent 的桌面/CLI 工具**

将 Claude Code、Codex、Antigravity、Copilot CLI、Cursor、Gemini CLI 等编码 Agent 聚合到同一窗口、命令行和 TypeScript API 中运行。使用用户已有的 Agent 登录与计费，自身不选模型、不内置 agent loop。提供会话管理、Agent 间工作交接（自动委托需 API 计费且为可选项）、run --verify 失败检查回传修复、审批与沙箱策略、每任务 MCP 服务器等机制。桌面版自带 Node.js；Agent CLI 由用户自行安装登录。不支持 Windows 桌面安装包，Windows 用命令行。1.x 的内置编码 Agent 已移至独立分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个窗口管理多个编码 Agent 的会话、待审批项与计划额度
- Agent 间手动交接工作，自动委托为 opt-in 且仅限 API 计费
- 统一的 TypeScript 驱动 API：相同的事件与结果模型
- run --verify 将失败的检查自动回传给 Agent 重试

## 适用场景

- 在桌面应用中同时查看和切换多个编码 Agent 的工作
- 用统一命令在不同 Agent CLI 之间切换执行任务
- 在自己的应用、Vite 开发服务器或网页中嵌入 Agent 面板

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Run your coding agents together.
> L81: The agent keeps its own login, billing and sandbox; GenAIcode picks no model and adds no
> L82: agent loop of its own.

## 星数曲线

```mermaid
xychart-beta
    title "gtanczyk/genaicode 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-26", "2026-12-05"]
    y-axis "stars" 46 --> 67
    line [52, 47, 65, 66, 66]
```

2026-11-02 52 → 2026-12-05 66（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `991aa0747b89` · [字段定义](../../DATASET.md)*
