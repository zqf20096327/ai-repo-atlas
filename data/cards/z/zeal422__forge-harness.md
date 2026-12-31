# zeal422/forge-harness

⭐ 4 · TypeScript · 推送 2026-12-30 · [GitHub](https://github.com/zeal422/forge-harness) · 个人维护

**面向开发者的全栈编码任务 LLM agent 框架，自带密钥接入**

围绕编码模型的 harness：流式 agent 循环（SSE 事件）、12 个内置工具加 MCP 服务器接入、三级权限系统（auto/default/plan）、SQLite 持久化会话与快照回退、160K 字符历史的上下文压缩。基于 Bun 与 Next.js 构建，22 个 provider 预设采用 BYOK（自备 API key）或 OAuth，API key 以 AES-256-GCM 加密存储。默认仅监听 127.0.0.1，对外开放需设置访问令牌。文档位于 docs/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个工具加 MCP 服务器接入，权限系统覆盖每次写入与 shell 调用
- 22 个 provider 预设（含本地 Ollama 与 OpenAI 兼容端点），BYOK 与 Anthropic OAuth
- SQLite 持久化历史与快照，每条用户消息支持代码/对话回退
- bubblewrap 命名空间沙箱与 HTTP hooks（preToolUse 可拦截调用）

## 适用场景

- 让模型在注册的项目文件夹内读写文件、运行命令并验证修改
- 需要细粒度权限审批与审计日志的编码 agent 工作流
- 通过 headless 模式从脚本驱动 agent 运行

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Forge is a full-stack LLM harness for coding tasks. The model does the coding; Forge is everything around it: a tool
> L22: - **Multi-provider with BYOK & OAuth**: 22 provider presets covering major hosted APIs, local Ollama, and custom Op

## 星数曲线

```mermaid
xychart-beta
    title "zeal422/forge-harness 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `24355dcefe41` · [字段定义](../../DATASET.md)*
