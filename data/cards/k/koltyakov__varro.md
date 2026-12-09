# koltyakov/varro

⭐ 31 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/koltyakov/varro) · [官网](https://marketplace.visualstudio.com/items?itemName=koltyakov.varro) · 个人维护

**VS Code 中的 OpenCode 工作台：项目感知聊天与并行会话**

一个在 VS Code 内运行 OpenCode 的扩展，提供项目感知聊天、并行 agent 会话、计划与变更审查、模型与权限控制、提交信息生成和使用量报告。OpenCode 本身负责 agents、providers、模型、skills 与 MCP 配置，Varro 读取该配置并呈现 VS Code 界面。支持 OpenCode v1/v2，支持 VS Code 与 VSCodium，其他 fork 有限支持；依赖已安装的 OpenCode CLI 并要求其在 PATH 或配置路径中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行会话：并排运行、排队与中途调整任务
- 编辑器上下文直接发送（选区、诊断、终端输出），无需复制粘贴
- 按会话的权限模式（Default/Auto/Full access）与计划/diff 审查
- /stats 跟踪 token、provider 配额与跨项目使用量

## 适用场景

- 在 VS Code 里同时管理多个 AI 编码会话
- 审查 AI 的计划与代码改动后再提交
- 跟踪团队多项目的 token 与配额消耗

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Varro runs OpenCode inside VS Code. It adds project-aware chat, parallel sessions, plan and change review, model and
> L13: OpenCode remains responsible for agents, providers, models, commands, skills, MCP servers, and their configuration.

## 星数曲线

```mermaid
xychart-beta
    title "koltyakov/varro 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-27", "2026-11-29", "2026-12-09"]
    y-axis "stars" 26 --> 32
    line [27, 28, 29, 30, 31, 31]
```

2026-11-10 27 → 2026-12-09 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `f40084aa950e` · [字段定义](../../DATASET.md)*
