# PsChina/deepseek-as-subagent

⭐ 63 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/PsChina/deepseek-as-subagent) · 个人维护

**让 DeepSeek 作为子代理在 Claude Code/Codex CLI 内运行的 MCP 服务器**

以 MCP 服务器形式把 DeepSeek 或本地 OpenAI 兼容模型接入 Claude Code/Codex CLI 作为子代理：被配置模型拥有独立的 7 工具代理循环（Read/Write/Edit/Bash/Glob/Grep/NotebookEdit），文件访问限定在工作区内，Bash 受限且凭证隔离。提供编码委托与只读分析委托两类入口、Flash/Pro 模型路由、可转向后台任务、任务契约（工具权限/读写范围/调用预算）与变更日志恢复机制。需 Python 3.10–3.12，面向已使用 Claude Code 等 MCP 客户端的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 子代理独立 7 工具循环：工具分发、文件 I/O、可选命令执行与多轮推理
- 编码/只读双通道：只读 API 无 Bash 与 Docker/Podman 依赖
- 任务契约：委托级工具权限、工作区相对读写范围与调用预算
- 崩溃安全的变更日志与恢复确认握手

## 适用场景

- 把多文件实现、机械重构、测试生成委托给更便宜的模型
- 静态文件分析交给只读委托通道
- 用本地 OpenAI 兼容模型替代托管 API 做子代理执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: > Run DeepSeek — or your own OpenAI-compatible local model — as a **real sub-agent** inside Claude Code / Codex CLI
> L84: This project gives the configured model **its own agent loop**: tool dispatch,
> L91: - **MCP server** (Python, stdio transport)

## 星数曲线

```mermaid
xychart-beta
    title "PsChina/deepseek-as-subagent 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-29", "2026-11-30", "2026-12-03"]
    y-axis "stars" 50 --> 64
    line [53, 54, 51, 58, 59, 60, 61, 62, 63]
```

2026-10-31 53 → 2026-12-03 63（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1b06ff2989cb` · [字段定义](../../DATASET.md)*
