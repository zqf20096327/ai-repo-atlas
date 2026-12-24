# LucasRPC/darkwing

⭐ 3 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/LucasRPC/darkwing) · [官网](https://lucasrpc.github.io/darkwing/) · 个人维护

**本地优先的 AI 编码 agent 运行壳，统一接入本地与云端 LLM**

Darkwing 是一个终端 CLI 形态的 AI 编码 agent 运行壳（harness），围绕保持上下文窗口精简设计：提供无损观察掩码、SQLite FTS5 跨会话记忆检索、持久化 Python code_mode 与 RLM 子查询、KV 缓存安全的时钟与 ACID savepoint 回滚。它自动发现 Strata、Ollama、LM Studio、llama.cpp、vLLM 等本地服务器，并通过桥接接入 Codex App-Server 与 Claude、GPT 等云端 API，提供 /resume 会话恢复、/verify 验证、双模型 PR 审查等命令。README 以 Python 源码安装方式提供，附 Terminal-Bench 等基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现 Strata/Ollama/LM Studio/llama.cpp/vLLM 等本地推理服务器
- SQLite FTS5 跨会话记忆检索与无损观察掩码（0 LLM 压缩调用）
- 订阅桥接 OpenAI Codex App-Server（官方 CLI stdio JSON-RPC）
- /resume 会话恢复、/undo ACID 回滚、双模型五视角 PR 审查

## 适用场景

- 在本地 GPU 上用开源模型驱动终端编码 agent
- 按配置文件在多个本地/云端模型间热切换
- 对 PR diff 做双模型交叉审查与失败归因

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A fast, local-first AI coding agent harness for local LLMs (`Qwen4`, `Llama`, `DeepSeek`) and cloud providers (`Co
> L76: |**Local Servers (Auto-Discovered)**|**Strata** (`:8084`, `v0.2.29 DFlash2` default), **Ollama** (`:11434`), **LM S
> L78: |**Cloud & Custom APIs**|**Anthropic Claude** (native `/v1/messages` + prompt caching + Extended Thinking), **OpenA

## 星数曲线

```mermaid
xychart-beta
    title "LucasRPC/darkwing 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `261645c89986` · [字段定义](../../DATASET.md)*
