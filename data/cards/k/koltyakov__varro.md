# koltyakov/varro

⭐ 32 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/koltyakov/varro) · [官网](https://marketplace.visualstudio.com/items?itemName=koltyakov.varro) · 个人维护

**VS Code 中的 OpenCode 工作台：项目感知聊天与并行 agent 会话**

将 OpenCode 嵌入 VS Code 运行的扩展：OpenCode 保留 agent、provider、模型、MCP 服务器等配置，Varro 读取该配置并提供图形界面。功能包括并排并行会话与队列、编辑器上下文直接发送（选区/诊断/终端输出）、每会话权限模式（Default/Auto/Full access）、计划与 diff 审查、commit message 草拟、跨项目 token 与配额统计、CSV 用量导出、桌面通知与手机端实验性伴生应用。支持 OpenCode v1/v2 与 VSCodium；桌面通知与听写需本地桌面宿主，不支持 SSH/WSL/容器。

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

- 并行会话侧栏运行，可排队、转向或替换进行中的任务
- 编辑器上下文免复制粘贴发送（选区、诊断、终端输出）
- 每会话权限模式与计划/diff 审查，桌面通知提醒待处理请求
- /stats 跨项目 token 与配额报告，支持 CSV 导出

## 适用场景

- 在 VS Code 中管理多个并行运行的 coding agent 会话
- 按会话控制 agent 工具执行权限并审查变更
- 跟踪团队跨项目的模型 token 用量与配额重置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Varro runs OpenCode inside VS Code. It adds project-aware chat, parallel sessions, plan and change review, model and
> L13: OpenCode remains responsible for agents, providers, models, commands, skills, MCP servers, and their configuration.

## 星数曲线

```mermaid
xychart-beta
    title "koltyakov/varro 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-11-29", "2026-12-19"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32]
```

2026-11-20 29 → 2026-12-19 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e28a4e775490` · [字段定义](../../DATASET.md)*
