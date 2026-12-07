# ahwurm/localharness

⭐ 83 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**面向本地 LLM 的开源 agent harness：YAML 定义 agent+工具+权限门**

自托管 agent harness，通过 OpenAI 兼容 API 连接本地运行时（可自行启动服务），以 YAML 定义 agent，提供内置工具、MCP server、每次工具调用前的权限门与在独立上下文工作的 helper agent。核心 agent 循环之外，memory、手机端、Discord、图像生成、自改进循环与无头浏览器均为可开关的插件；支持 Claude Code 插件布局的安装。数据全部本地保存，零遥测，MIT 许可。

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

- 支持 vLLM、llama.cpp、Ollama、LM Studio 四种运行时，按模型文件估算上下文窗口与启动方式
- YAML 定义 agent，内置读写/搜索/bash/python/MCP 工具与权限门
- 插件化架构：memory、mobile、Discord、图像、browser 等一键开关
- 兼容 Claude Code 插件布局的安装与适配报告

## 适用场景

- 在自己机器上运行编码与研究 agent，无需账号与遥测
- 用消费级硬件跑本地模型执行较长复杂任务
- 通过终端/Zed/手机/Discord 多端驱动本地 agent 会话

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: LocalHarness is an open-source, self-hosted agent harness for local LLMs. It connects to a model you serve over an O
> L48: Point it at vLLM, llama.cpp, Ollama or LM Studio; the agents, tools, permission gate and plugins are the same on al

## 星数曲线

```mermaid
xychart-beta
    title "ahwurm/localharness 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 49 --> 86
    line [52, 66, 68, 69, 70, 72, 74, 75, 76, 77, 79, 80, 82, 83, 83]
```

2026-11-07 52 → 2026-12-07 83（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `964bf96a3129` · [字段定义](../../DATASET.md)*
