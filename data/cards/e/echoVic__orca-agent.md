# echoVic/orca-agent

⭐ 520 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/echoVic/orca-agent) · [官网](https://orcaagent.dev/) · 个人维护 · 中文 README

**面向开发者的 DeepSeek 原生终端编码 Agent**

以 Rust 编写、本地运行的终端 coding agent：接受任务后读取代码、编辑文件、运行命令并验证结果，支持 TUI 交互与 `orca exec` 脚本/CI 两种使用方式。直接使用 DeepSeek 的推理与工具调用语义（SSE 流式、前缀缓存友好提示、上下文管理、重试）。提供 suggest/auto-edit/full-auto/plan 四级执行模式与按文件夹信任、MCP 服务器接入、子代理与工作流、会话恢复/分叉/回滚检查点、macOS Computer Use 等机制。需配置 DeepSeek API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接使用 DeepSeek 推理与工具调用语义，SSE 流式输出
- suggest/auto-edit/full-auto/plan 执行模式与按文件夹信任机制
- 支持 MCP 服务器、子代理与工作流的持久执行与恢复
- 文件编辑前的内容寻址检查点与 /rewind 回滚

## 适用场景

- 在终端中让 AI 读写代码、运行命令并完成任务
- 在 CI 或脚本中以 headless 方式运行编码任务
- 通过 MCP 接入浏览器等外部工具辅助开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Orca Agent is a DeepSeek-native coding agent for your terminal.
> L14: for interactive work or `orca exec` for scripts and CI. Orca is built in Rust,

## 星数曲线

```mermaid
xychart-beta
    title "echoVic/orca-agent 星数(近 12 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-01"]
    y-axis "stars" 508 --> 522
    line [510, 512, 513, 509, 513, 516, 518, 519, 520, 521, 520, 520]
```

2026-10-29 510 → 2026-12-01 520（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d5adf4292beb` · [字段定义](../../DATASET.md)*
