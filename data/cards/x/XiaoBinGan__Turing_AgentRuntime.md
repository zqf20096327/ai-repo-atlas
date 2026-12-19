# XiaoBinGan/Turing_AgentRuntime

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/XiaoBinGan/Turing_AgentRuntime) · [官网](https://xiaobingan.github.io/Turing_AgentRuntime/) · 个人维护 · 中文 README

**生产形态的 LLM Agent 运行时，团队可共享的骨架**

面向企业场景的 LLM Agent 运行时框架：提供控制循环、状态归属、工具分发、治理、可观测性与持久化，把提示词与业务规则留给应用层。核心零第三方依赖（纯标准库），通过 SPI 支持可插拔的向量后端、LLM 提供者、MCP 传输、沙箱与追踪器。含补丁式上下文协议（写入需 owner 裁决）、六个终止条件与三层死锁检测的有界循环。尚未发布 PyPI，需从 GitHub 仓库安装；可选集成（FastAPI、Redis、Qdrant、MCP SDK 等）通过 requirements.txt 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 补丁协议上下文：写入声明 owner，归属表裁决合法性，补丁日志兼作轨迹与回放源
- 有界控制循环：六个终止条件与三层死锁检测
- 核心运行时零第三方依赖，外部系统经 SPI 协议可插拔
- 附带验证脚本：2410 测试、11 端到端场景、负载与混沌演练

## 适用场景

- 多个团队共享同一套 Agent 运行时而各自维护提示词与合规规则
- 为企业 Agent 系统搭建治理、审计与可观测性基础设施
- 本地标准库环境跑通最小 Agent 循环后再按需接入外部后端

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Turing Agent Runtime** — a production-shaped runtime for LLM agents. It provides the **shape** — control
> L40: - Optional, pluggable everything: vector backends, memory providers, sandboxes,
> L83: 5. **SPI everywhere, dependencies nowhere.** The core runtime imports nothing

## 星数曲线

```mermaid
xychart-beta
    title "XiaoBinGan/Turing_AgentRuntime 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-03 3 → 2026-12-19 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `23142af1ee63` · [字段定义](../../DATASET.md)*
