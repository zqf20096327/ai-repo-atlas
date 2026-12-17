# Balanov/uncut

⭐ 105 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Balanov/uncut) · [官网](https://balanov.pro/uncut/) · 个人维护

**无头编码 agent 运行器：不静默截断上下文的 CLI**

用 Go 编写的编码 agent harness，编译为约 7 MB 静态二进制，通过 stdin/stdout 提供 read、write、replace、run_command 四个工具与 agent 循环。设计上不摘要、不裁剪、不静默截断：每次模型调用发送完整对话历史，provider 截断响应时以 exit 3 显式报错而非输出部分结果。支持追加式 JSONL 会话（可恢复、可回放）、`--json` NDJSON 事件流、AGENTS.md 注入系统提示。面向 shell 管道、CI 任务、容器与 agent 实验，无 TUI、遥测与沙箱（模型可以当前用户权限执行 shell 命令）。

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

- 四个工具 + agent 循环，单个静态 Go 二进制，无运行时依赖
- 每次调用发送完整历史，provider 截断时显式失败（exit 3）
- 追加式 JSONL 会话，失败步骤不写入、可恢复
- 任意 OpenAI 兼容端点，含本地模型；MIT，837 行实现

## 适用场景

- 在 CI 或容器中以非交互方式让 agent 修复测试
- 通过管道把 diff/日志交给 agent 分析而不丢字节
- 回放 JSONL 会话审查 agent 的完整执行过程
- 接本地模型做 agent 行为实验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: - Four tools over plain stdin/stdout - read, write, run, and the agent loop itself.
> L31: UNCUT is a tiny coding-agent harness for shell pipelines, CI jobs, containers, and agent experiments. It deliberate
> L40: - **Provider neutral.** Works with OpenAI-compatible Chat Completions endpoints, including local servers.

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/uncut 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-17"]
    y-axis "stars" 85 --> 286
    line [270, 105, 101, 102, 103, 105, 104, 102, 101, 102, 103, 105, 105]
```

2026-11-18 270 → 2026-12-17 105（-165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6921cdaf6a22` · [字段定义](../../DATASET.md)*
