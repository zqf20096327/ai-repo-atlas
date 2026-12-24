# ahwurm/localharness

⭐ 93 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**本地 LLM 的自托管编码 agent harness，替代闭源方案**

LocalHarness 是面向本地模型的开源自托管 agent harness：通过 OpenAI 兼容 API 连接 vLLM、llama.cpp、Ollama、LM Studio 或自动启动模型服务，以 YAML 定义 agent，提供工具、MCP 服务器、每次工具调用前的权限门与独立上下文的辅助 agent。核心为 agent 循环，记忆、手机端、Discord、图像生成、自改进循环与无头浏览器均为可一键开关的插件；支持读取模型文件估算上下文窗口、MoE 专家驻留 RAM、无原生工具调用时的 XML 回退。会话与日志全部本地存储，无账号与遥测，MIT 许可。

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

- 支持 vLLM/llama.cpp/Ollama/LM Studio 四种运行时，统一 OpenAI 兼容客户端
- 每次工具调用前置权限门，读不可信内容的 agent 不获修改类工具
- 插件体系：memory、mobile、Discord、image（ComfyUI）、browser、autoresearch
- 兼容 Claude Code 插件布局，可安装外部插件并输出 fit 报告

## 适用场景

- 在自己机器上用本地模型跑编码与研究 agent
- 为消费级硬件按模型文件自动配置合适的启动与上下文窗口
- 从终端、Zed、手机或 Discord 驱动同一会话
- 给闭源 agent harness 换成本地可控方案

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: LocalHarness is an open-source, self-hosted agent harness for local LLMs. It connects to a model you serve over an O
> L48: Point it at vLLM, llama.cpp, Ollama or LM Studio; the agents, tools, permission gate and plugins are the same on al

## 星数曲线

```mermaid
xychart-beta
    title "ahwurm/localharness 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 76 --> 94
    line [77, 79, 80, 82, 83, 84, 86, 87, 89, 91, 93, 93]
```

2026-11-25 77 → 2026-12-24 93（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8dceb9a10905` · [字段定义](../../DATASET.md)*
