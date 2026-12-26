# ahwurm/localharness

⭐ 94 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**为本地 LLM 提供的自托管编码 agent harness**

LocalHarness 是一个面向本地模型的开源自托管 agent harness：通过 OpenAI 兼容 API 连接 vLLM、llama.cpp、Ollama 或 LM Studio 等运行时（也可代为启动服务器），以 YAML 定义 agent，配备工具、MCP 服务器、每次工具调用前的权限门、以及各自独立上下文的辅助 agent。核心很小，memory、手机端、Discord、图像生成、自改进循环和无头浏览器均为插件，一条命令启停。按模型文件尺寸适配上下文窗口与启动参数，无原生工具调用的模型提供 XML 回退。零遥测，MIT 许可，需 Python 3.12+ 与 uv。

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

- 支持 vLLM、llama.cpp、Ollama、LM Studio 等四种运行时，统一走 OpenAI 兼容客户端
- YAML 定义 agent，内建读写、grep、bash、web 搜索、MCP 等工具与权限门
- 从 GGUF tensor 表读取尺寸、按 GPU/RAM 容量适配启动参数，MoE 专家可留在 RAM
- 插件化架构（memory/image/mobile/browser/dispatch/autoresearch）可一条命令启停

## 适用场景

- 在消费级硬件上本地运行编码与研究 agent
- 为本地模型配置工具调用、MCP 与权限控制
- 通过终端、Zed、手机或 Discord 驱动本地 agent 会话

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: LocalHarness is an open-source, self-hosted agent harness for local LLMs. It connects to a model you serve over an O
> L44: Agents are YAML. A project's agents live in its `.localharness/agents/` and yours in `~/.localharness/agents/`, the

## 星数曲线

```mermaid
xychart-beta
    title "ahwurm/localharness 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 76 --> 95
    line [77, 79, 80, 82, 83, 84, 86, 87, 89, 91, 93, 94, 94]
```

2026-11-27 77 → 2026-12-26 94（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `92742875e111` · [字段定义](../../DATASET.md)*
