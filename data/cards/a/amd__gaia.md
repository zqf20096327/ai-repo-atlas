# amd/gaia

⭐ 1,690 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/amd/gaia) · [官网](https://github.com/amd/gaia) · 组织维护

**面向 PC 本地 AI agent 的开源框架与 SDK**

AMD 开源的 agent 框架与 SDK（MIT），提供 Python 和 C++ 两套 SDK，用于构建、运行和嵌入本地 AI agent。原生 agent gaiacpp 是 11–19 MB 的单一二进制文件，默认在本机运行模型，覆盖 Windows、macOS（Apple Silicon）与 Linux，针对 AMD Ryzen AI PC 调优，可选接入云端模型。附带旗舰 GAIA agent、桌面应用、终端 UI、RAG 文档索引、语音（Whisper ASR + Kokoro TTS）与视觉（Qwen3-VL-4B）能力，并可通过 SKILL.md 与 evals 扩展和评测 agent。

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

- Python 与 C++ 双 SDK，gaiacpp 原生二进制 11–19 MB、无 Python 运行时
- 本地推理默认运行，支持 air-gapped 部署与 local_ai_only 网络策略
- RAG 支持 50+ 文件格式的索引与语义检索，集成 MCP 外部工具
- Agent Factory：skills、eval 基准与 --fix 自动修复循环

## 适用场景

- 在本地 PC 上运行对话、文档问答与文件操作 agent
- 处理医疗、金融等敏感数据的本地/离线部署
- 为自己的应用嵌入 gaiacpp 或通过 OpenAI 兼容服务暴露 agent
- 用 SKILL.md 与 evals 构建和改进自定义 agent harness

## 场景标签

`Agent 框架` `RAG` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L14: **GAIA** is AMD's open-source (MIT) agent framework and harness, with Python and C++ SDKs, for building, running an
> L23: |**Build with GAIA**: make an agent harness with skills, evals and the SDK|Composing skills, Agent evals, SDK refer
> L28: The terminal UI also supports optional **Fireworks AI** and **AMD LLM Gateway** chat through Lemonade. Use `/provid

## 星数曲线

```mermaid
xychart-beta
    title "amd/gaia 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 1627 --> 1692
    line [1632, 1633, 1639, 1661, 1666, 1668, 1671, 1670, 1672, 1677, 1680, 1681, 1682, 1681, 1684, 1685, 1684, 1685, 1686, 1687]
```

2026-11-27 1,632 → 2026-12-26 1,687（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `44a021ddf5f0` · [字段定义](../../DATASET.md)*
