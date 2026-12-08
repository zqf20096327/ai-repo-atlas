# amd/gaia

⭐ 1,672 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/amd/gaia) · [官网](https://github.com/amd/gaia) · 组织维护

**AMD 开源本地 AI agent 框架，供开发者在自有 PC 上构建运行 agent**

GAIA 是 AMD 以 MIT 许可开源的 agent 框架与 SDK，提供 Python 与 C++ 两套 SDK，用于构建、运行和嵌入本地 AI agent。默认在本机运行模型，支持 Windows、macOS（Apple Silicon）与 Linux，针对 AMD Ryzen AI PC（NPU+iGPU）做硬件加速，亦可选择性接入云端模型。核心组件包括旗舰 GAIA agent（对话、文档、数据、网页、记忆与技能）、原生 C++ 程序 gaiacpp（11-19 MB 单二进制）、桌面应用与终端 UI，并具备 RAG 检索、Whisper 语音、MCP 工具集成与 Agent Factory 评测自动修复循环。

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

## 能力要点

- Python 与 C++ 双 SDK，gaiacpp 为 11-19 MB 无 Python 依赖的单二进制
- 默认本地推理，支持 air-gapped 部署与 local_ai_only 网络策略
- RAG 系统支持 50+ 文件格式的索引与语义检索
- Agent Factory 提供 eval 基准与 --fix 自动修复循环，支持 MCP 集成

## 适用场景

- 在本地 PC 上构建和运行 AI agent 处理文档与数据
- 把 gaiacpp 嵌入自己的应用或作为 OpenAI 兼容服务提供
- 面向医疗、金融等场景做隐私敏感的本地 agent 部署
- 用技能文件（SKILL.md）扩展 agent 而无需写代码

## 场景标签

`Agent 框架` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L1: # GAIA Logo AMD GAIA: open-source agent framework and SDK for local AI agents
> L14: **GAIA** is AMD's open-source (MIT) agent framework and harness, with Python and C++ SDKs, for building, running an
> L69: - **Agent SDK** — Base class with tool orchestration, state management, and error recovery

## 星数曲线

```mermaid
xychart-beta
    title "amd/gaia 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1612 --> 1677
    line [1617, 1620, 1621, 1623, 1624, 1625, 1626, 1628, 1632, 1633, 1632, 1633, 1639, 1661, 1666, 1668, 1671, 1670, 1672, 1672]
```

2026-11-08 1,617 → 2026-12-08 1,672（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8ecf010a0723` · [字段定义](../../DATASET.md)*
