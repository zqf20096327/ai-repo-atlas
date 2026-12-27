# Balanov/uncut

⭐ 105 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Balanov/uncut) · [官网](https://balanov.pro/uncut/) · 个人维护

**给开发者的无头无损编码 Agent 运行壳（单二进制 CLI）**

以单个静态 Go 二进制发布的编码 agent harness，面向 shell 管道、CI 任务、容器与 agent 实验。提供 read/write/replace/run_command 四个工具与 agent 循环，每次模型调用发送完整历史，不做截断、摘要或静默输出上限；供应商截断响应时以退出码 3 显式报错而非当作成功。支持 append-only JSONL 会话的保存与恢复、NDJSON 事件输出、读取工作区 AGENTS.md，仅支持文本与工具调用（非流式 Chat Completions），不支持图像。README 明确其非沙箱，模型以用户权限执行 shell 命令。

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

- 单 7 MB 静态二进制，无运行时依赖，覆盖 Linux/macOS/Windows 与 amd64/arm64
- 全量上下文传递，供应商截断输出时显式失败（退出码 3）
- append-only JSONL 会话可完整回放与恢复
- 任意 OpenAI 兼容端点可用，含本地模型

## 适用场景

- 在 CI 或容器中无人值守运行修复测试的编码任务
- 通过管道把 git diff 或日志交给 agent 分析
- 配合本地 Ollama 模型进行 agent 实验
- 需要可回放完整会话记录的 agent 调试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: UNCUT — the lossless, headless coding agent harness. One static binary, four tools, zero silent context cuts.
> L31: UNCUT is a tiny coding-agent harness for shell pipelines, CI jobs, containers, and agent experiments. It deliberate
> L40: - **Provider neutral.** Works with OpenAI-compatible Chat Completions endpoints, including local servers.

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/uncut 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-27"]
    y-axis "stars" 100 --> 106
    line [105, 104, 102, 101, 102, 103, 105, 105]
```

2026-11-28 105 → 2026-12-27 105（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dd6eb87c1b8e` · [字段定义](../../DATASET.md)*
