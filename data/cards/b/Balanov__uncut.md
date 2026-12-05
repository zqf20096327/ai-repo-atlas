# Balanov/uncut

⭐ 102 · Go · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Balanov/uncut) · [官网](https://balanov.pro/uncut/) · 个人维护

**给 shell/CI 场景的无界面编码 agent：完整传输上下文与结果**

UNCUT 是用 Go 编写的单静态二进制（约 7 MB）编码 agent harness，面向 shell 管道、CI 任务、容器与 agent 实验。每次模型调用发送全部对话，文件内容与命令输出不做截断；当 provider 因输出上限切断响应时以退出码 3 显式报错而非呈现部分答案。无 TUI、遥测、自动重试或上下文压缩。通过 OpenAI 兼容 Chat Completions 端点接入模型（含本地服务器），提供 read_file/write_file/replace/run_command 四个工具与追加式 JSONL 会话恢复。不支持图像与非 UTF-8 输入，且非沙箱——模型命令以用户权限执行。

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

- 无静默截断：完整传输文件与命令输出，provider 截断时显式报错（exit 3）
- 单静态 Go 二进制，无运行时与第三方依赖，支持 Linux/macOS/Windows、amd64/arm64
- 四种工具（读写文件、单处替换、运行命令）与追加式 JSONL 会话恢复
- --json 输出 NDJSON 事件流，支持 Unix 管道输入与 AGENTS.md 系统提示

## 适用场景

- 在 CI 任务或脚本中让 agent 修复失败的测试
- 把 git diff 或日志通过管道交给模型审查
- 用本地模型（如 Ollama）在容器里运行无界面编码 agent
- 需要可复现、可审计的 agent 会话记录与传输验证

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L20: UNCUT is a tiny coding-agent harness for shell pipelines, CI jobs, containers, and agent experiments. It deliberate
> L29: - **Provider neutral.** Works with OpenAI-compatible Chat Completions endpoints, including local servers.
> L31: - **Forkable.** 837 lines of implementation Go, four tools, one provider protocol, one agent loop, MIT license.

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/uncut 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 3 --> 294
    line [27, 257, 263, 265, 266, 267, 270, 105, 101, 102, 103, 105, 104, 102, 101, 102, 102]
```

2026-11-02 27 → 2026-12-05 102（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4e67a8b2a6e4` · [字段定义](../../DATASET.md)*
