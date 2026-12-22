# jgmontoya/shaka

⭐ 29 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jgmontoya/shaka) · 个人维护

**给 AI 编码助手提供共享上下文、记忆与安全钩子的本地框架**

本地运行的 provider 无关框架，围绕 Claude Code、Codex、opencode、Pi 等 AI 编码助手添加统一层：会话启动时通过 hooks 注入推理框架、记忆协议与项目知识索引；提供基于 markdown 的 skills（任务手册）、可链式组合的 workflows、跨会话的记忆搜索，以及将破坏性命令（如 force push、删库）写入 provider 权限系统的安全钩子。通过 MCP 服务器或原生插件暴露两个内置工具（inference 与 memory-search）。安装依赖 Bun 1.2+ 和至少一个受支持的助手，无独立聊天界面。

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

- session-start/session-end hooks 注入上下文并写入记忆，载荷控制在 9,000 字节内
- 破坏性命令（force push、删库、擦盘）需用户批准的安全规则
- markdown 形式的 skills 与可组合的 workflows
- customizations/ 目录覆盖 system/ 默认文件，升级不触碰用户文件

## 适用场景

- 让多个 AI 编码助手共享同一套偏好、工作流与项目知识
- 跨会话检索以往工作记录而无需重读完整 transcript
- 防止 AI 助手在未经确认的情况下执行破坏性 git 或磁盘操作

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Shaka is a local, provider-agnostic framework for shaping how AI coding assistants work. It adds shared context, reu
> L7: AI-assisted development depends on more than the model. The surrounding runtime decides what context gets injected, 

## 星数曲线

```mermaid
xychart-beta
    title "jgmontoya/shaka 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-20", "2026-12-22"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-23 28 → 2026-12-22 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4ce194c75103` · [字段定义](../../DATASET.md)*
