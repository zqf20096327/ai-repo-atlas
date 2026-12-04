# Oeditus/yoke

⭐ 58 · Elixir · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Oeditus/yoke) · [官网](https://yoke.yokerhood.com/) · 个人维护

**面向 DeepSeek 等模型的 Elixir CLI 编码代理 harness**

纯 Elixir 与 Erlang/OTP 编写的 agentic CLI 编码 harness，默认接入官方 DeepSeek API，原生支持 OpenRouter、OpenCode Go 及 SGLang、Ollama、LM Studio、vLLM 本地推理引擎。基于 José Valim 的进程隔离架构：Brain（GenServer 会话）与 Hands（工具执行）分离，工具可在本地、远程 Erlang 节点或 Docker 容器运行；提供 OTP 监督树容错、状态检查点与 /undo 回滚、工具热重载、并行子代理与批量任务引擎。支持 Reasoning/Silent 两种思维链模式及按名称自动识别推理模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Brain/Hands 进程隔离，OTP 监督树隔离工具执行失败
- 检查点快照支持 /undo 时间回滚与状态分支
- 原生支持 OpenRouter、OpenCode Go 及 SGLang/Ollama/LM Studio/vLLM 本地后端
- Reasoning/Silent 模式切换，流式渲染思维链

## 适用场景

- 在终端用 DeepSeek 模型执行 agentic 编码任务
- 通过本地 Ollama 配置零 API 费用运行代理工作流
- 需要工具失败不中断会话的长时间编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  An agentic CLI coding harness (originally built for DeepSeek models,) purely on Elixir &amp; Erlang/OTP
> L11: An agentic CLI coding harness for **DeepSeek** models (`deepseek-chat` V3, `deepseek-coder` V2.5, and `deepseek-rea
> L22: In traditional AI harnesses (typically single-threaded Node.js or Python runtimes), a tool execution error or unhan

## 星数曲线

```mermaid
xychart-beta
    title "Oeditus/yoke 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04"]
    y-axis "stars" 51 --> 60
    line [54, 52, 55, 56, 57, 58, 59, 58, 58]
```

2026-11-01 54 → 2026-12-04 58（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8385ea6da086` · [字段定义](../../DATASET.md)*
