# ahwurm/localharness

⭐ 91 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**面向本地 LLM 的自托管编码/研究 agent 运行框架**

自托管 agent harness：通过 OpenAI 兼容 API 连接本地模型（或代为启动模型服务器），用 YAML 定义 agent，提供工具、MCP 服务器、每次工具调用前的权限门，以及各自独立上下文的辅助 agent。核心是小型 agent 循环，记忆、手机端、Discord、图像生成、自改进循环、无头浏览器均为可一键开关的插件。面向在自有硬件上运行本地模型的用户，无账号、无遥测，会话数据存本地 .localharness 目录，MIT 许可。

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

- 支持 vLLM、llama.cpp、Ollama、LM Studio 四种本地运行时，统一经 OpenAI 兼容客户端接入
- 每次工具调用前的权限门与不可信内容下的 fail-closed 工具限制
- 零遥测，会话与日志存本地，支持 --private 会话不保留任何记录
- 兼容 Claude Code 插件布局的插件安装，并给出适配报告

## 适用场景

- 在自己机器上搭建编码或研究 agent，不依赖闭源服务
- 在消费级硬件上按模型文件自动配置上下文窗口并启动模型服务
- 通过终端、Zed、手机或 Discord 驱动同一 agent 会话

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: LocalHarness is an open-source, self-hosted agent harness for local LLMs. It connects to a model you serve over an O
> L7: **The agent harness, metaharness, and runtime for your local models**

## 星数曲线

```mermaid
xychart-beta
    title "ahwurm/localharness 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 75 --> 92
    line [76, 77, 79, 80, 82, 83, 84, 86, 87, 89, 91, 91]
```

2026-11-22 76 → 2026-12-21 91（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `00a99d5a392b` · [字段定义](../../DATASET.md)*
