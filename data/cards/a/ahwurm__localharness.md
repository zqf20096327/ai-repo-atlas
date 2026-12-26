# ahwurm/localharness

⭐ 94 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**面向本地 LLM 的自托管 coding agent 运行框架**

LocalHarness 是一个自托管的 agent harness：通过 OpenAI 兼容 API 接入本地模型（或代为启动模型服务），以 YAML 定义 agent，内置工具、MCP 服务器与每次工具调用前的权限门；核心运行 agentic 循环，记忆、手机端、Discord、图像生成、无头浏览器等以插件形式启停。支持 vLLM、llama.cpp、Ollama、LM Studio 等运行时，模型无原生工具调用时提供 XML 回退。要求 Python 3.12 与 uv，会话与日志全部存本地，零遥测，MIT 许可。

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

- 以 YAML 定义 agent，内置读写/搜索/bash/python/MCP 工具与权限门
- 支持 vLLM、llama.cpp、Ollama、LM Studio、Strata、Basalt 六种运行时接入
- 插件式架构（memory/mobile/dispatch/browser 等）一条命令启停
- 兼容安装 Claude Code 布局编写的插件，并输出适配报告

## 适用场景

- 在本地消费级硬件上运行编码/研究 agent，不依赖云端账户
- 为自己的本地模型搭建或替换 agent harness
- 通过手机或 Discord 在本地网络内驱动 agent 会话

## 场景标签

`Agent 框架` `编码 Agent` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L9: LocalHarness is an open-source, self-hosted agent harness for local LLMs. It connects to a model you serve over an O
> L48: Point it at vLLM, llama.cpp, Ollama or LM Studio; the agents, tools, permission gate and plugins are the same on al
> L76: Plugins written for Claude Code, in its plugin layout, install with `localharness plugins install <folder-or-git-ur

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `717bed8888ec` · [字段定义](../../DATASET.md)*
