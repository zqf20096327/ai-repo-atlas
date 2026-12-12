# Undertaker-afk/minimal-code

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Undertaker-afk/minimal-code) · 个人维护

**为开发者提供的低 token 消耗编码 agent（Rust+GPUI）**

用 Rust 编写、GPUI 构建桌面前端的编码 agent，以坐标行编辑替代引用旧代码来降低 token 消耗：文件版本、已见行、命令输出留在 harness 而非上下文窗口，模型仅发送行号引用；提供 mc CLI、Ratatui 终端 UI 与 GPUI 桌面应用三种前端，共享 mc-runtime 会话。支持沙箱、审批、SQLite 会话存储与全文搜索。状态为早期开发，部分里程碑验收检查未通过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按行坐标编辑，单次调用可改多个文件的多处位置
- mc CLI、Ratatui TUI、GPUI 桌面应用三种前端共享同一核心
- 支持 OS 沙箱运行与逐网络主机的允许/拒绝审批
- 每个请求、工具调用与结果记录 token 台账

## 适用场景

- 在桌面或终端里让 agent 完成代码修改任务
- 需要对命令执行做沙箱与逐条审批的开发流程
- 在 CI/基准测试中以 headless 方式运行 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A coding agent that spends the fewest tokens per finished task.
> L41: - **Three front-ends over one core:** the `mc` CLI (plain text or JSONL), a Ratatui terminal UI and the GPUI deskto
> L43: - **Providers.** Anthropic Messages, OpenAI Responses, OpenAI-compatible endpoints and Ollama; several providers at

## 星数曲线

```mermaid
xychart-beta
    title "Undertaker-afk/minimal-code 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `65d8065fd2a7` · [字段定义](../../DATASET.md)*
