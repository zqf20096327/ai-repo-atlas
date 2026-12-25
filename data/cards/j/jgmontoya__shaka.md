# jgmontoya/shaka

⭐ 29 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jgmontoya/shaka) · 个人维护

**给 AI 编码助手提供共享上下文、记忆与安全钩子的本地框架**

面向在真实项目中使用 AI 编码助手的开发者，本框架在助手外层提供统一的基础设施：通过 hooks 在会话开始注入推理框架、记忆协议与项目知识，在会话结束写入记忆；以 markdown skills 承载可复用任务手册，workflows 串联多步流程，MCP 服务器把推理与记忆检索工具暴露给支持的助手，并写入权限规则在破坏性命令前请求确认。全部数据本地存储于 XDG 目录，system/ 与 user/ 分离，升级不覆盖用户文件。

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

- hooks 机制在会话开始加载上下文、会话结束写入记忆（payload 限 9,000 字节）
- MCP 服务器与各助手插件桥接统一暴露 inference 与 memory-search 工具
- customizations/ 覆盖 system/ 的定制机制，升级不触碰用户文件
- 对 Claude Code/Codex 写入权限规则，破坏性命令前等待确认

## 适用场景

- 让多个 AI 编码助手共享同一套偏好、指令与记忆
- 在 AI 执行 force push 等破坏性命令前加一道人工确认
- 沉淀项目知识与工作流供后续会话复用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Shaka is a local, provider-agnostic framework for shaping how AI coding assistants work. It adds shared context, reu
> L7: AI-assisted development depends on more than the model. The surrounding runtime decides what context gets injected, 
> L11: - **MCP tools** expose Shaka tools, including inference and memory search, to providers that speak MCP.

## 星数曲线

```mermaid
xychart-beta
    title "jgmontoya/shaka 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-20", "2026-12-25"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-26 28 → 2026-12-25 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `debd4f55cff8` · [字段定义](../../DATASET.md)*
