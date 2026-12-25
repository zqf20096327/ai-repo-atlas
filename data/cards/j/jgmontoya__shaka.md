# jgmontoya/shaka

⭐ 29 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jgmontoya/shaka) · 个人维护

**为 AI 编码助手提供共享上下文、记忆与安全钩子的本地框架**

本地运行的 provider 无关框架，围绕 Claude Code、Codex、opencode、Pi 等 AI 编码助手注入统一层：会话启动时通过 hooks 加载推理核心、记忆协议与项目知识索引，会话结束时写入记忆；提供 MCP 工具（推理桥接与记忆搜索）、markdown 技能手册、多步骤工作流，以及通过供应商权限系统拦截 force push、删库等破坏性命令。要求 Bun 1.2+ 与至少一个受支持助手，目录结构区分用户/记忆/定制内容并在升级时保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 会话钩子自动注入上下文并持久化记忆（payload 限制在 9000 字节内）
- MCP 工具暴露 provider 无关的推理与记忆搜索能力
- 权限规则在 Claude Code/Codex 上拦截 force push、删库等破坏性命令
- customizations/ 覆盖机制保证用户文件在升级中不被触碰

## 适用场景

- 在多个 AI 编码助手之间共享同一套指令与偏好记忆
- 为团队沉淀可复用的技能手册与多步骤工作流
- 防止 AI 助手执行破坏性 git/disk 命令

## 场景标签

`工作流自动化` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Shaka is a local, provider-agnostic framework for shaping how AI coding assistants work. It adds shared context, reu
> L5: It is built for developers who use AI assistants on real projects and want those assistants to remember preferences,
> L7: AI-assisted development depends on more than the model. The surrounding runtime decides what context gets injected, 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7848144551c9` · [字段定义](../../DATASET.md)*
