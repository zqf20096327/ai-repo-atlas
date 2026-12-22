# jgmontoya/shaka

⭐ 29 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jgmontoya/shaka) · 个人维护

**为 AI 编码助手提供共享记忆、技能与安全钩子的本地框架**

本地运行、提供商无关的基础设施层，围绕 Claude Code、Codex、opencode、Pi 等 AI 编码助手注入共享上下文：会话启动钩子加载推理框架、记忆协议与项目知识（负载控制在 9,000 字节内），会话结束写回摘要；提供基于 markdown 的技能与命令模板、可链式编排的工作流、MCP 工具服务器（推理与记忆搜索）以及破坏性命令的权限规则。用户内容、记忆与自定义目录在升级时不被覆盖。依赖 Bun 运行时，git clone 后经 bun install/link 安装，shaka init 自动检测已装助手并完成配置。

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

- 会话钩子注入上下文并自动写回记忆摘要，支持关键词记忆搜索
- 破坏性命令（force push、删库等）先经用户批准的权限规则
- customizations/ 覆盖机制，自定义文件在升级中保留
- 以 MCP 服务器或原生插件形式向四种助手暴露同一套工具定义

## 适用场景

- 多个 AI 编码助手间共享偏好、记忆与工作流约定
- 防止助手执行 force push 或删除仓库等破坏性操作
- 沉淀项目专属的技能与命令模板供后续会话复用

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Shaka is a local, provider-agnostic framework for shaping how AI coding assistants work. It adds shared context, reu
> L5: It is built for developers who use AI assistants on real projects and want those assistants to remember preferences,
> L11: - **MCP tools** expose Shaka tools, including inference and memory search, to providers that speak MCP.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6b1f8f1c53b2` · [字段定义](../../DATASET.md)*
