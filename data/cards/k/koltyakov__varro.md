# koltyakov/varro

⭐ 37 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/koltyakov/varro) · [官网](https://varro.one) · 个人维护

**在 VS Code 内运行 OpenCode 的工作台扩展，管理 AI 编码会话**

Varro 是一个 VS Code/VSCodium 扩展，在编辑器内运行 OpenCode：提供项目感知聊天、并行会话、计划与变更审查、模型与权限控制、提交信息生成和用量统计。OpenCode 负责代理、模型、技能与 MCP 配置，Varro 读取该配置并为其提供图形界面。要求本机已安装 OpenCode 并加入 PATH，或通过设置指定可执行文件路径；支持 OpenCode v1 与 v2。桌面通知与语音听写功能要求本地桌面环境，不支持 SSH/WSL/容器。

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

- 并行会话管理：侧边并排运行、队列排队、中途引导
- 编辑器上下文直接发送：选区、诊断、终端输出，无需复制粘贴
- 按会话选择权限模式（Default/Auto/Full access），审查计划与 diff
- 跨项目 token、配额与用量报告，支持 CSV 导出

## 适用场景

- 在 VS Code 里同时管理多个 OpenCode 编码会话
- 按会话控制 AI 工具执行权限并审查变更
- 跟踪各项目的模型 token 与配额消耗

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Varro runs OpenCode inside VS Code. It adds project-aware chat, parallel sessions, plan and change review, model and
> L13: OpenCode remains responsible for agents, providers, models, commands, skills, MCP servers, and their configuration.

## 星数曲线

```mermaid
xychart-beta
    title "koltyakov/varro 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 30 --> 38
    line [31, 32, 33, 35, 36, 37, 37]
```

2026-12-03 31 → 2027-01-01 37（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `08ce5540883d` · [字段定义](../../DATASET.md)*
