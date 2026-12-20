# cymoo/lovia

⭐ 20 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/cymoo/lovia) · [官网](https://cymoo.github.io/lovia) · 个人维护 · 中文 README

**轻量 Python agent 框架：可作库、本地助手或自建基座**

lovia 是一个 Python agent 框架，提供三层使用方式：作为库提供 agent 循环（工具、流式输出、会话、审批、上下文管理）；通过 `lovia web` 运行现成的本地浏览器助手，支持文件编辑、shell、记忆、技能和 MCP；也可作为构建自己 harness 的基座（default_app/create_app）。核心仅依赖 httpx、pydantic、pyyaml，其余为可选。支持 OpenAI 兼容端点与 Anthropic 模型、多 agent 子任务、检查点恢复、上下文压缩。1.0 起声明 stable，MIT 许可。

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

- 一个 agent 循环，三层使用：库 / 现成本地助手 / 自建基座
- 核心仅三个硬依赖（httpx、pydantic、pyyaml），其余为可选 extras
- 支持敏感工具审批、会话检查点恢复、上下文压缩保持 prompt 缓存
- web UI 支持多工作区、SSH/容器执行、微信/Telegram 扩展

## 适用场景

- 在自己的 Python 项目中引入 agent 循环并调用工具
- 在本地项目文件夹中运行助手编辑文件、执行命令
- 基于现成 UI 或 JSON+SSE API 搭建自己的 agent 应用

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11: **One agent loop, three ways to use it.** lovia is a Python agent framework you
> L19: |**A library**|An agent loop in ordinary Python: tools, streaming, sessions, approvals, context management|`pip ins
> L20: |**A ready-made harness**|A local assistant that works in your project folders, with files, shell, memory, skills a

## 星数曲线

```mermaid
xychart-beta
    title "cymoo/lovia 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-03", "2026-12-20"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-21 18 → 2026-12-20 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cf6dab021d54` · [字段定义](../../DATASET.md)*
