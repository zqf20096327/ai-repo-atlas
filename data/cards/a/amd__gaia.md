# amd/gaia

⭐ 1,686 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/amd/gaia) · [官网](https://github.com/amd/gaia) · 组织维护

**AMD 开源本地 AI agent 框架与 SDK，可在 PC 上构建运行本地智能体**

AMD 以 MIT 许可开源的 agent 框架与工具链，提供 Python 与 C++ SDK，用于构建、运行和嵌入本地 AI agent。原生 agent gaiacpp 为单个二进制文件（11-19 MB），无需 Python 运行时；Python harness（gaiapy）提供完整工具集，二者可互换切换。支持桌面应用、终端 UI、OpenAI 兼容服务器、MCP 等多种运行方式，通过 Lemonade 可选接入云服务商。要求 AMD Ryzen AI 300 系列或 Apple Silicon 处理器、16GB 起内存。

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

- gaiacpp 原生 agent：11-19 MB 单文件，中位峰值内存 17 MB，启动低于 50 ms
- Agent Factory：技能、eval 基准与 gaia eval agent --fix 自动修复循环
- 40 个内置工具：文件读写、shell、文档、代码搜索、网页搜索（经 MCP）
- Whisper ASR + Kokoro TTS 语音集成，Qwen3-VL-4B 图像文字提取

## 适用场景

- 在 Ryzen AI PC 上本地运行带文档问答与记忆的个人 agent
- 把 gaiacpp 嵌入自有应用或作为 OpenAI 兼容服务器提供
- 需要离线/air-gapped 部署的场景中运行 agent 工作负载
- 用 SDK 的技能与 eval 机制构建并迭代自己的 agent harness

## 场景标签

`Agent 框架` `文档问答` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L14: **GAIA** is AMD's open-source (MIT) agent framework and harness, with Python and C++ SDKs, for building, running an
> L24: |**Embed GAIA**: put gaiacpp, the native agent, inside your own app, behind any OpenAI client, MCP or a script|Embe
> L69: - **Agent SDK** — Base class with tool orchestration, state management, and error recovery

## 星数曲线

```mermaid
xychart-beta
    title "amd/gaia 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 1627 --> 1691
    line [1633, 1632, 1633, 1639, 1661, 1666, 1668, 1671, 1670, 1672, 1677, 1680, 1681, 1682, 1681, 1684, 1685, 1684, 1685, 1686]
```

2026-11-25 1,633 → 2026-12-24 1,686（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2272ba6fb55d` · [字段定义](../../DATASET.md)*
