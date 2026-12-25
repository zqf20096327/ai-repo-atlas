# Milos5611/hoply

⭐ 21 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Milos5611/hoply) · [官网](https://hoply.dev) · 个人维护

**macOS 菜单栏面板：监控多个 AI 编码 agent 的会话、用量与费用**

面向同时运行多个 AI 编码 agent 的 macOS 用户：通过 hooks 与 OpenTelemetry/转录文件读取 Claude Code、Codex CLI、Copilot CLI、Antigravity CLI、Copilot in JetBrains、Qwen Code 的会话状态，按仓库分组、把等待用户的会话置顶并通知；本地数据库记录用量与 API 等价费用，读取 Claude/Codex/Antigravity 计划限额；监控本地模型服务器的速度、KV cache 与排队请求。提供面板、⌥Space 命令面板与 Dashboard，另有 $10 的 iPhone 伴侣应用。监听仅绑定 127.0.0.1，数据留在本机（iCloud 同步可关）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按仓库分组实时会话，等待用户输入/授权的会话置顶并通知
- 本地用量历史与按项目/模型/天的 API 等价费用统计
- Claude 5 小时与每周限额进度、burn rate 与 80%/95% 告警
- 监控 vLLM、llama.cpp、Ollama、LM Studio 等 OpenAI 兼容本地服务器指标

## 适用场景

- 同时跑多个编码 agent，不想反复切终端查看状态
- 统计各项目/各模型的花费并跟踪订阅计划限额
- 在手机上查看会话并批准或回复 agent

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **A Mac menu bar app that shows what your AI coding agents are doing, what they cost, and when they need you.**
> L83: - **Local model servers.** vLLM, tensorfold, llama.cpp, SGLang, TGI, Ollama, LM Studio and other OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "Milos5611/hoply 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e4911217385b` · [字段定义](../../DATASET.md)*
