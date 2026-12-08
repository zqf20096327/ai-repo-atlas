# Balanov/uncut

⭐ 103 · Go · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Balanov/uncut) · [官网](https://balanov.pro/uncut/) · 个人维护

**无头编码 agent 运行壳：完整上下文传输、截断显式报错**

单文件静态 Go 二进制（约 7 MB，837 行实现）构成的编码 agent 壳，提供 read_file/write_file/replace/run_command 四个工具与 agent 循环，经 stdin/stdout 驱动。每次模型调用发送完整对话历史，不做摘要、裁剪或静默截断；供应商截断响应时以 exit code 3 显式失败而非返回部分结果。会话为 append-only JSONL 可重放；支持任意 OpenAI 兼容端点（含本地服务器）、NDJSON 事件输出、AGENTS.md 读取。无 TUI、遥测与自动重试；非沙箱，模型可以当前用户权限执行 shell 命令。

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

- 完整上下文传输，供应商截断时显式失败（exit 3）而非静默裁剪
- 单静态二进制，无运行时依赖，Linux/macOS/Windows amd64+arm64
- append-only JSONL 会话，可断点恢复且拒绝写入无效记录
- 兼容任意 OpenAI Chat Completions 端点，本地模型无需 API key

## 适用场景

- 在 shell 管道与 CI 任务中让 agent 审查 diff 或定位测试失败原因
- 本地模型下运行编码 agent 实验（如 qwen3:8b）
- 需要可重放、可审计完整会话记录的 agent 运行
- 容器环境中的无人值守编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: UNCUT is a tiny coding-agent harness for shell pipelines, CI jobs, containers, and agent experiments. It deliberate
> L40: - **Provider neutral.** Works with OpenAI-compatible Chat Completions endpoints, including local servers.
> L222: Binary files and invalid UTF-8 are rejected explicitly. UNCUT uses non-streaming Chat Completions and supports tex

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/uncut 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 85 --> 286
    line [257, 263, 265, 266, 267, 270, 105, 101, 102, 103, 105, 104, 102, 101, 102, 103, 103]
```

2026-11-08 257 → 2026-12-08 103（-154）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e7a4324cb07f` · [字段定义](../../DATASET.md)*
