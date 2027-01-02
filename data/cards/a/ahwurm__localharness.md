# ahwurm/localharness

⭐ 99 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**本地 LLM 的自托管编码 agent 运行框架**

面向本地模型的开源自托管 agent harness：连接 OpenAI 兼容 API（vLLM、llama.cpp、Ollama、LM Studio）或自行启动模型服务器，以 YAML 定义 agent，提供工具、MCP 服务器、每次工具调用前的权限门，以及各自运行在独立上下文的辅助 agent。核心运行 agentic 循环；memory、手机端、Discord、图像生成、自我改进循环与无头浏览器均为可一键启停的插件。支持 Docker 与二进制方式启动 vLLM，内存为本地 SQLite，MIT 许可。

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

- 支持 vLLM/llama.cpp/Ollama/LM Studio 四种运行时，统一走 OpenAI 兼容客户端
- 每次工具调用前的权限门；读取不可信内容的 agent 不获得改动机器的工具
- 按模型 GGUF 张量表与上下文窗口自动适配启动配置，MoE 专家可留驻 RAM
- 兼容 Claude Code 插件布局的插件安装与适配报告

## 适用场景

- 在消费级硬件上运行本地编码/研究 agent
- 为自定义 agent harness 获取事件流、日志与性能数据基础
- 通过手机或 Discord 在本地网络驱动 agent 会话

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: LocalHarness is an open-source, self-hosted agent harness for local LLMs. It connects to a model you serve over an O
> L50: Point it at vLLM, llama.cpp, Ollama or LM Studio; the agents, tools, permission gate and plugins are the same on al

## 星数曲线

```mermaid
xychart-beta
    title "ahwurm/localharness 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 79 --> 99
    line [80, 82, 83, 84, 86, 87, 89, 91, 93, 94, 96, 97, 98, 98]
```

2026-12-04 80 → 2027-01-02 98（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `48cd1297abae` · [字段定义](../../DATASET.md)*
