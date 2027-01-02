# Oeditus/yoke

⭐ 66 · Elixir · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Oeditus/yoke) · [官网](https://yoke.yokerhood.com/) · 个人维护

**基于 Elixir/OTP 的 DeepSeek agentic CLI 编码工具**

用 Elixir 与 Erlang/OTP 构建的 agentic CLI 编码工具，最初为 DeepSeek 模型设计，也支持 OpenRouter、OpenCode Go 与本地推理引擎。架构上把认知状态（Brain GenServer）与工具执行（Hands Executor）分离，提供 OTP 监督树故障隔离、执行前状态检查点与 /undo 回滚、插件热重载、并行子代理，以及远程 Erlang 节点/Docker 容器执行。REPL 内可切换模型、端点，并控制推理链（CoT）输出或静默模式；通过 `.yoke/config.json` 配置。安装方式含 brew、二进制与源码编译（窗外行）。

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

- Brain/Hands 进程隔离架构，OTP 监督树隔离工具执行故障
- 检查点快照支持 /undo 时间回退与状态分支
- 支持 DeepSeek 官方 API、OpenRouter、OpenCode Go 及 SGLang/Ollama/LM Studio/vLLM 本地后端
- 推理模式与静默模式切换，CoT 实时流式渲染

## 适用场景

- 在终端用 DeepSeek 模型进行代理式编码与多工具任务
- 通过本地 Ollama/vLLM 运行本地模型做离线编码会话
- 把工具执行分发到远程 Erlang 节点或 Docker 容器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  An agentic CLI coding harness (originally built for DeepSeek models,) purely on Elixir &amp; Erlang/OTP
> L11: An agentic CLI coding harness for **DeepSeek** models (`deepseek-chat` V3, `deepseek-coder` V2.5, and `deepseek-rea
> L22: In traditional AI harnesses (typically single-threaded Node.js or Python runtimes), a tool execution error or unhan

## 星数曲线

```mermaid
xychart-beta
    title "Oeditus/yoke 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 57 --> 67
    line [58, 59, 60, 61, 62, 63, 64, 65, 66, 66]
```

2026-12-04 58 → 2027-01-02 66（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d5818ff80007` · [字段定义](../../DATASET.md)*
