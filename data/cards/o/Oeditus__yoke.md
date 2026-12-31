# Oeditus/yoke

⭐ 66 · Elixir · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Oeditus/yoke) · [官网](https://yoke.yokerhood.com/) · 个人维护

**基于 Elixir/OTP 的 agentic CLI 编码 harness，面向 DeepSeek 模型**

用 Elixir 与 Erlang/OTP 构建的终端编码代理 harness，默认接入 DeepSeek 官方 API（deepseek-chat/coder/reasoner），并支持 OpenRouter、OpenCode Go 端点及 SGLang/Ollama/LM Studio/vLLM 本地推理引擎。架构上采用 Brain/Hands 进程分离：认知状态运行于隔离的 GenServer，工具执行可分发至本地、远程 Erlang 节点或 Docker 容器；提供 OTP 监督树故障隔离、时空检查点回滚、工具热重载、并行子代理与并发任务引擎。支持 Reasoning/Silent 两种思维链模式切换及本地/远程 provider 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Brain/Hands 解耦架构：GenServer 会话进程与工具执行分离，故障由 OTP 监督树隔离
- 检查点快照支持 /undo 时间回退与状态分支，工具可热重载
- 支持 DeepSeek/OpenRouter/OpenCode Go 与本地引擎（SGLang/Ollama/LM Studio/vLLM）
- Reasoning/Silent 模式控制思维链输出，REPL 内可实时切换

## 适用场景

- 在终端里用 DeepSeek 模型进行代码生成、重构与调试
- 通过 OpenRouter 免费端点调用 llama/qwen 等模型
- 本地 GPU 运行 Ollama 量化模型进行零 API 费用编码
- 利用 OTP 分布式节点把工具执行分发到远程主机或容器

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: An agentic CLI coding harness for **DeepSeek** models (`deepseek-chat` V3, `deepseek-coder` V2.5, and `deepseek-rea
> L22: In traditional AI harnesses (typically single-threaded Node.js or Python runtimes), a tool execution error or unhan
> L121: While `yoke` defaults to the official remote **DeepSeek API** (`https://api.deepseek.com/chat/completions` with `d

## 星数曲线

```mermaid
xychart-beta
    title "Oeditus/yoke 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 57 --> 67
    line [59, 58, 59, 60, 61, 62, 63, 64, 65, 66, 66]
```

2026-12-02 59 → 2026-12-31 66（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `12eab78a44e3` · [字段定义](../../DATASET.md)*
