# ahwurm/localharness

⭐ 77 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**为本地 LLM 提供开源自托管 coding agent 运行框架**

面向本地运行模型的 agent harness：通过 OpenAI 兼容 API 接入用户已在本地运行的模型（vLLM、llama.cpp、Ollama、LM Studio），或代为启动模型服务；agent 以 YAML 定义，配备工具、MCP 服务器与覆盖每次工具调用的权限门。核心为小型 agent 循环，记忆、手机端、Discord、图像生成、自改进循环与无头浏览器以插件形式按需启停。面向希望在自己机器上运行 coding/research agent、且无需账号与遥测的用户。README 标注为早期阶段（pre-1.0），接口与配置模式可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 接入 vLLM、llama.cpp、Ollama、LM Studio 四种本地运行时（OpenAI 兼容客户端）
- YAML 定义 agent，含工具、MCP 服务器与 fail-closed 权限门
- 从 GGUF 张量表为 llama.cpp 启动定价、按 GPU/RAM 容量放置 MoE 专家权重
- 插件式架构：memory、mobile、Discord、图像生成（ComfyUI）、无头浏览器按需启停

## 适用场景

- 在自己机器上用本地模型运行 coding/research agent
- 将封闭源的 agent harness 替换为本地模型方案
- 给无原生工具调用的本地模型接入 XML/Hermes 回退工具调用
- 通过终端、Zed、手机页面或 Discord 驱动同一 agent 会话

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: LocalHarness is an open-source, self-hosted agent harness for local LLMs. It connects to a model you serve over an O
> L46: ## Supported runtimes
> L48: Point it at vLLM, llama.cpp, Ollama or LM Studio; the agents, tools, permission gate and plugins are the same on al

## 星数曲线

```mermaid
xychart-beta
    title "ahwurm/localharness 星数(近 15 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-30"]
    y-axis "stars" 50 --> 79
    line [54, 55, 56, 57, 52, 66, 68, 69, 70, 72, 74, 75, 76, 77, 77]
```

2026-10-28 54 → 2026-11-30 77（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `80bb827b570d` · [字段定义](../../DATASET.md)*
