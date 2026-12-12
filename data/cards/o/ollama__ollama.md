# ollama/ollama

⭐ 189,919 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ollama/ollama) · [官网](https://ollama.com) · 组织维护

**本地/云端运行开源大模型的推理工具，提供 CLI 与 REST API**

Ollama 提供本地与云端运行开源模型（Gemma、DeepSeek、Qwen 等）的运行时，通过安装脚本覆盖 macOS/Windows/Linux，官方 Docker 镜像可容器化部署。核心机制包括：ollama run/launch 命令行启动模型、REST API（localhost:11434）运行与管理模型、官方 Python/JavaScript SDK，以及基于 llama.cpp 的推理后端。文档另收录大量第三方客户端、框架与 SDK 的社区集成清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.2 天,年发版 100,447 位贡献者
- 涨星:近 1 天 **+202**(自 20261016 起算)
- 安装:pypi 包 `ollama` 月下载 13,275,724
- 平台:WINDOWS / MACOS / LINUX / WEB · 协议:OLLAMA

## 能力要点

- 一条命令运行模型并与 Claude Code、Copilot 等工具集成（ollama launch）
- REST API 与官方 Python/JavaScript SDK（pip/npm 安装）
- 基于 llama.cpp 的推理后端，官方 Docker 镜像 ollama/ollama
- 维护覆盖聊天界面、编辑器、RAG、Agent 等类别的社区集成清单

## 适用场景

- 在本机隐私环境下运行开源大模型
- 为自建 Agent/应用提供本地模型推理后端
- 通过 REST API 将模型接入现有工作流

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L86: Ollama has a REST API for running and managing models.
> L123: ## Supported backends

## 星数曲线

```mermaid
xychart-beta
    title "ollama/ollama 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 186586 --> 190203
    line [186887, 186969, 187081, 187264, 187425, 187564, 187663, 187763, 187838, 187882, 187915, 188129, 188241, 188330, 188405, 188525, 188666, 188838, 188999, 189131, 189255, 189380, 189533, 189779, 189902]
```

2026-11-13 186,887 → 2026-12-12 189,902（+3,015）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-22 · 置信度 high · 依据 README sha `0b766a71b26a` · [字段定义](../../DATASET.md)*
