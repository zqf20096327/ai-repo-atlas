# koltyakov/varro

⭐ 37 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/koltyakov/varro) · [官网](https://varro.one) · 个人维护

**VS Code 中的 OpenCode 工作台：项目管理型 AI 聊天与并行会话**

一个在 VS Code/VSCodium 内运行 OpenCode 的扩展：OpenCode 负责代理、提供商、模型、MCP 与配置，Varro 读取该配置并提供图形界面，包括会话浏览与归档、并排多会话、编辑器上下文发送、队列与权限模式（Default/Auto/Full access）、计划与 diff 审查、commit 信息草拟、令牌与用量统计及 CSV 导出。需另行安装 OpenCode 并加入 PATH；桌面通知与听写功能要求本地桌面环境，不支持 SSH/WSL/容器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在同一工作台管理 OpenCode 会话、队列、权限与模型选择
- 发送选区、诊断、终端输出等编辑器上下文，无需复制粘贴
- 跨项目令牌/费用/配额用量统计与 CSV 导出（/stats）
- 从暂存变更草拟 commit 信息，且不自动提交

## 适用场景

- 在 VS Code 图形界面里并行运行与跟踪多个 coding agent 会话
- 按会话控制工具执行权限并审查计划与 diff
- 统计各项目、各模型的令牌消耗与配额重置时间

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Varro runs OpenCode inside VS Code. It adds project-aware chat, parallel sessions, plan and change review, model and
> L13: OpenCode remains responsible for agents, providers, models, commands, skills, MCP servers, and their configuration.

## 星数曲线

```mermaid
xychart-beta
    title "koltyakov/varro 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 30 --> 38
    line [31, 32, 33, 35, 36, 37, 37]
```

2026-12-04 31 → 2027-01-02 37（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `94049b28f77f` · [字段定义](../../DATASET.md)*
