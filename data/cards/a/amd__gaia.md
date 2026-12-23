# amd/gaia

⭐ 1,685 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/amd/gaia) · [官网](https://github.com/amd/gaia) · 组织维护

**AMD 开源本地 AI agent 框架与 SDK，可嵌入应用**

AMD 以 MIT 许可开源的 agent 框架与 SDK，提供 Python 和 C++ 两套接口，用于构建、运行和嵌入本地 AI agent。本地推理默认在本机运行模型，支持 Windows、macOS（Apple Silicon）与 Linux，针对 AMD Ryzen AI PC 调优，可选用云端模型。原生 agent gaiacpp 是 11–19 MB 的免 Python 运行时二进制，亦可作为 OpenAI 兼容服务器或 MCP 服务暴露。桌面应用与终端 UI 提供聊天、文档索引、RAG、语音与视觉能力。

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

- Python/C++ 双 SDK，gaiacpp 单二进制 11–19 MB、中位内存约 17 MB
- 本地默认推理，支持 air-gapped 部署与 local_ai_only 网络策略
- RAG 系统支持 50+ 文件格式索引与语义检索
- Agent Factory：技能、eval 基准与自动修复循环

## 适用场景

- 在企业内网或离线环境运行本地 AI agent
- 把 gaiacpp 作为 OpenAI 兼容服务或 MCP 工具嵌入自己的应用
- 在 AMD Ryzen AI PC 上用 NPU+iGPU 做硬件加速推理
- 用技能与 eval 流程构建和改进自己的 agent harness

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L14: **GAIA** is AMD's open-source (MIT) agent framework and harness, with Python and C++ SDKs, for building, running an
> L69: - **Agent SDK** — Base class with tool orchestration, state management, and error recovery
> L117: pip install amd-gaia

## 星数曲线

```mermaid
xychart-beta
    title "amd/gaia 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1627 --> 1690
    line [1632, 1633, 1632, 1633, 1639, 1661, 1666, 1668, 1671, 1670, 1672, 1677, 1680, 1681, 1682, 1681, 1684, 1685, 1684, 1685, 1685]
```

2026-11-24 1,632 → 2026-12-23 1,685（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `04e133262667` · [字段定义](../../DATASET.md)*
