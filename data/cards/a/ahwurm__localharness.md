# ahwurm/localharness

⭐ 91 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**本地 LLM 的开源编码 agent 运行框架，自托管、零遥测**

LocalHarness 是自托管的 agent harness，通过 OpenAI 兼容 API 接入本地模型（vLLM、llama.cpp、Ollama、LM Studio），也可代为启动模型服务。YAML 定义 agent 与工具、MCP 服务器，每次工具调用前设权限门；内存、手机端、Discord、图像生成、自改进循环、无头浏览器均为可开关插件。按模型文件尺寸适配上下文窗口，无原生工具调用的模型提供 XML 回退。需 Python 3.12+ 与 uv，会话数据存本地，MIT 许可。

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
- 每次工具调用前的权限门与不可信内容隔离（fail closed）
- metaharness 将大任务拆为多 agent 流水线，每步后接 critic
- 插件化架构：memory/mobile/dispatch/browser/image 等一条命令开关

## 适用场景

- 在没有账号与遥测的本机运行编码/研究 agent
- 在消费级硬件上按模型文件自动匹配上下文窗口启动服务
- 通过手机或 Discord 在自有网络内驱动 agent 会话
- 安装 Claude Code 布局的开源插件并查看适配报告

## 场景标签

`Agent 框架` `编码 Agent` `多智能体` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L9: LocalHarness is an open-source, self-hosted agent harness for local LLMs. It connects to a model you serve over an O
> L48: Point it at vLLM, llama.cpp, Ollama or LM Studio; the agents, tools, permission gate and plugins are the same on al

## 星数曲线

```mermaid
xychart-beta
    title "ahwurm/localharness 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 75 --> 92
    line [76, 77, 79, 80, 82, 83, 84, 86, 87, 89, 91, 91]
```

2026-11-21 76 → 2026-12-20 91（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b7431a59abc0` · [字段定义](../../DATASET.md)*
