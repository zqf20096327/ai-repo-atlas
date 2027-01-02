# amd/gaia

⭐ 1,697 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/amd/gaia) · [官网](https://github.com/amd/gaia) · 组织维护

**AMD 开源本地 AI agent 框架：在 PC 上构建运行私有 agent**

AMD 开源（MIT）的本地 AI agent 框架与 SDK，提供 Python 与 C++ SDK，用于构建、运行和嵌入本地 agent。原生 agent gaiacpp 为 18–28 MB 单一二进制，默认在本机推理以保持数据私密，支持离线部署，针对 AMD Ryzen AI PC（NPU+iGPU）调优，可选通过 Lemonade 接入 Fireworks AI 或 AMD LLM Gateway 云端模型，可用 network_policy 设为仅本地。提供桌面应用、终端 UI、CLI、RAG 文档索引、语音（Whisper ASR + Kokoro TTS）与 MCP 集成。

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

- gaiacpp 单二进制原生 agent，无 Python 运行时，支持 serve 为 OpenAI 兼容服务器
- Agent Factory：skills、eval 基准与 --fix 自动修复循环
- 本地推理优先，可配置 local_ai_only 拒绝所有云端模型
- RAG 支持 50+ 文件格式的索引与语义检索

## 适用场景

- 在 Ryzen AI PC 上离线运行本地 AI agent 处理敏感数据
- 用 Python/C++ SDK 构建并评测自己的 agent harness
- 把 gaiacpp 嵌入自有应用，通过 MCP 提供工具能力
- 对 Gmail/Outlook 邮箱做本地 agent 读取与搜索

## 场景标签

`Agent 框架` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L14: **GAIA** is AMD's open-source (MIT) agent framework and harness, with Python and C++ SDKs, for building, running an
> L68: - **Agent Factory** — Skills, an eval benchmark, and `gaia eval agent --fix`, which patches failing scenarios and r

## 星数曲线

```mermaid
xychart-beta
    title "amd/gaia 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1666 --> 1699
    line [1668, 1671, 1670, 1672, 1677, 1680, 1681, 1682, 1681, 1684, 1685, 1684, 1685, 1686, 1687, 1690, 1691, 1696, 1695, 1697, 1697]
```

2026-12-04 1,668 → 2027-01-02 1,697（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7e09a1d7add3` · [字段定义](../../DATASET.md)*
