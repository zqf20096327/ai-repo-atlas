# cymoo/lovia

⭐ 22 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/cymoo/lovia) · [官网](https://cymoo.github.io/lovia) · 个人维护 · 中文 README

**轻量 Python agent 框架：库+内置本地助手+自建应用基座**

lovia 是一个 Python agent 框架，核心依赖仅 httpx、pydantic、pyyaml，通过 OpenAI 或 Anthropic 兼容 API 接入托管或本地模型。提供三条使用路径：用 `@tool` 注册类型化函数构建 agent；运行 `lovia web` 获得可分析数据、编辑文件、执行命令的本地助手；用 serve/create_app/default_app 等公开 API 给 agent 加聊天界面或 HTTP API。支持后台任务、运行中追加指令、上下文压缩、审批与预算、会话与检查点恢复；provider、workspace、memory、skills、MCP 共用同一插件接口。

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

- @tool 注册类型化函数，Pydantic 校验结构化输出，异步优先 API
- 内置 lovia web 助手：编辑文件、执行命令、后台任务、AGENTS.md 与 skills 加载
- 审批机制、运行预算、会话历史与检查点恢复（幂等标记防重复调用）
- provider/插件接口统一，支持 MCP 服务器与 WeChat/Telegram 扩展

## 适用场景

- 在 Python 中为业务流程构建带工具调用的 agent
- 在本地项目中运行助手做数据分析、改文件、跑命令
- 给自己的 agent 快速加聊天页面和 HTTP API
- 对接 OpenAI 兼容的本地或托管模型服务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: **lovia is a lightweight, extensible Python agent framework with a built-in local AI assistant.**
> L18: The core depends only on `httpx`, `pydantic` and `pyyaml`. Connect to hosted
> L64: **A transparent runtime.** Follow model calls, tool execution,

## 星数曲线

```mermaid
xychart-beta
    title "cymoo/lovia 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-30 19 → 2026-12-29 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8cdd902783f2` · [字段定义](../../DATASET.md)*
