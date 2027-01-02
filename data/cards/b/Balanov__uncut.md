# Balanov/uncut

⭐ 106 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Balanov/uncut) · [官网](https://balanov.pro/uncut/) · 个人维护

**无头编程 agent 运行外壳：全量上下文、显式失败、单二进制**

UNCUT 是一个面向 shell 管道、CI 任务、容器与 agent 实验的编程 agent 运行外壳。它每次模型调用发送完整对话历史，不做截断、摘要或静默裁剪；当 provider 截断响应时以错误退出（exit 3）而非返回部分结果。提供 read_file/write_file/replace/run_command 四个工具、追加式 JSONL 会话可完整回放、--json 输出 NDJSON 事件。单个静态 Go 二进制，无运行时依赖，仅支持 OpenAI 兼容 Chat Completions 端点与非流式文本+工具调用。README 明确其非沙箱，模型可执行 shell 命令。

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

- 每次调用发送完整上下文，provider 截断时显式报错（exit 3）
- append-only JSONL 会话，运行可完整回放与续接
- 7MB 单静态二进制，Linux/macOS/Windows、amd64/arm64，无运行时依赖
- 支持任意 OpenAI 兼容端点，含本地模型服务器

## 适用场景

- 在 shell 管道中对 diff 或日志跑一次编程 agent 任务
- 在 CI 或容器中运行无人值守的代码修复步骤
- 用本地模型做 agent 实验且要求结果可复现、事件可审计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: UNCUT is a tiny coding-agent harness for shell pipelines, CI jobs, containers, and agent experiments. It deliberate
> L40: - **Provider neutral.** Works with OpenAI-compatible Chat Completions endpoints, including local servers.
> L42: - **Forkable.** 837 lines of implementation Go, four tools, one provider protocol, one agent loop, MIT license.

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/uncut 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2026-12-30", "2027-01-02"]
    y-axis "stars" 101 --> 107
    line [102, 103, 105, 106, 106]
```

2026-12-04 102 → 2027-01-02 106（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b2afec2644e7` · [字段定义](../../DATASET.md)*
