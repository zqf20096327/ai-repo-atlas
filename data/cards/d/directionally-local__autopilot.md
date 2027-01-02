# directionally-local/autopilot

⭐ 224 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/directionally-local/autopilot) · [官网](https://directionallylocal.com/autopilot) · 组织维护

**BYOK 的开源终端编程 agent 与 SDK，支持 25+ 模型供应商**

以 TypeScript 编写的终端编程 agent，可直接使用自有 API key 接入 OpenRouter、Anthropic、OpenAI、DeepSeek、Ollama 等 25+ 供应商，或经 GitHub 登录使用每周免费 token。提供 Plan/Edit/Auto 三种权限模式、破坏性操作护栏与 /undo 恢复点、沙箱化 subagent、LSP+MCP 扩展、SQLite+嵌入的跨会话记忆、按轮次成本统计与 headless SDK（createAgentSession API 与 JSONL RPC）。安装经 curl 脚本、npm、Homebrew 或 npx；更新经 dl 安装器而非 npm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自有 key 模式下模型调用直达所选供应商，不代理不加价
- Plan/Edit/Auto 模式与凭证读取、内网访问的注入防护
- 沙箱化 subagent、headless SDK 与无人值守长任务检查点
- LSP 语义代码智能与 MCP 外部工具扩展

## 适用场景

- 用自己的 API key 在终端跑编程 agent 并按轮次核算成本
- 用本地 GPU 经 vLLM 跑私有模型驱动编程 agent
- 从其他编程 agent 导入既有规则与 MCP 配置继续使用
- 以 SDK 方式在自有工具中嵌入 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11:  Runs on OpenRouter, OpenAI, DeepSeek, Ollama and more
> L30: On the free tier, model calls go through Directionally Local's free tier service to its model host; it keeps usage 
> L46: - **Subagents** — By default, the coordinator assesses substantial tasks for independent research and may delegate 

## 星数曲线

```mermaid
xychart-beta
    title "directionally-local/autopilot 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 221 --> 226
    line [222, 223, 225, 224, 224]
```

2026-12-04 222 → 2027-01-02 224（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `673f1bce59ee` · [字段定义](../../DATASET.md)*
