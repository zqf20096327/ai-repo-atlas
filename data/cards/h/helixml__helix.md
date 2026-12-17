# helixml/helix

⭐ 833 · Go · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/helixml/helix) · [官网](https://helix.ml) · 组织维护

**私有化部署的编程 Agent 机群平台：规格驱动看板管理多 Agent**

Helix 在自有基础设施上运行多个编码 Agent 组成的机群：每个 Agent 获得独立的 GPU 加速桌面沙箱（浏览器、终端、文件系统、GUI 应用），工作通过规格驱动的看板组织，流程覆盖 Backlog 到 Merged 六个阶段，Agent 完成后向用户的仓库提交 PR。支持 Claude Code、Codex、Gemini CLI 等多种 Agent harness 及 ACP 协议，可接入托管或自托管 LLM。附带 RAG、可观测性、多租户认证、计费等组件，可端到端自托管包括气隙环境。许可对个人、教育、小型企业免费，大型商用需购买许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 Agent 独立的 GPU 加速流式桌面沙箱，文件系统去重实现单机多 Agent 高密度隔离
- 规格驱动看板流程：规划 Agent 写 spec，用户审批后实施并开 PR
- 支持 Claude Code/Codex/Gemini CLI/Qwen Code/Goose 等 harness，任务中途可切换且上下文保留
- 附 RAG、MCP 兼容、令牌追踪与成本分析、OIDC 单点登录、计费计量等完整组件

## 适用场景

- 在自有服务器上并行运行多个编码 Agent 处理团队 backlog
- 通过审批规格书的方式控制 Agent 的实现方案再放行编码
- 在气隙或私有化环境接入自托管 vLLM 模型运行 Agent
- 多团队按组织/角色隔离使用统一 Agent 平台并计量花费

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Run a fleet of coding agents on your own infrastructure. Each agent gets its own GPU-accelerated desktop; you org
> L18: It runs with the agent harnesses you already use (Claude Code, Codex, Gemini CLI, Qwen Code, or any ACP-compatible 
> L69: - **Self-hosted models** — attach any OpenAI-compatible endpoint as an external provider. This includes **vLLM**: p

## 星数曲线

```mermaid
xychart-beta
    title "helixml/helix 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 831 --> 836
    line [832, 833, 834, 833, 834, 835, 834, 833, 832, 833, 833]
```

2026-11-18 832 → 2026-12-17 833（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `634539515143` · [字段定义](../../DATASET.md)*
