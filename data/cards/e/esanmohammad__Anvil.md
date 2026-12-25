# esanmohammad/Anvil

⭐ 21 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/esanmohammad/Anvil) · [官网](https://drive.google.com/file/d/1IHTQiLEQ4tulpdbUzI2iD5dmy82jBK-m/view?usp=sharing) · 个人维护

**自托管 AI 编码流水线：按阶段混用多家 LLM 完成开发到 PR**

开源自托管的 AI 编码代理，将 clarify→plan→build→review→PR 流程组织为可跨仓库展开的流水线。核心机制：按阶段路由到八个内置 provider（本地 Ollama/OpenCode 或云端），BYOK 使用自有密钥；provider 故障时链式 failover；本地大模型经 exclusive_slot FIFO 队列串行占用 GPU；带实时成本账本、OpenTelemetry 可观测、SQLite 持久化执行与租约仲裁。限制：面向 Node 18+ 环境，无托管版，需自行部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按阶段（而非按次运行）路由到八个内置 provider，单一流水线可混用多家模型
- 故障自动 failover：liveness 探测 + UpstreamError 检测，模型烧毁后同层降级
- exclusive_slot 串行化：多本地大模型共享单 GPU，含权重驱逐与入侵者检测
- 知识库以 MCP server（code-search-mcp）形式独立暴露，兼容任意 MCP 客户端

## 适用场景

- 用自有 API 密钥在多个仓库自动化功能开发到提 PR 的全流程
- 在单 GPU 机器上轮换运行多个本地大模型完成各阶段任务
- 通过成本账本与阶段策略控制各阶段模型档次和支出上限
- 把知识库检索接入 Claude Code、Cursor 等 MCP 客户端

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L11:  Anvil is an open-source, self-hosted AI coding agent — an end-to-end LLM pipeline
> L13:  local via Ollama &amp; OpenCode. It speaks the Model Context Protocol (MCP) and uses your own
> L80: Eight providers ship in the box. One config file picks them per

## 星数曲线

```mermaid
xychart-beta
    title "esanmohammad/Anvil 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `5a0ee2391fbe` · [字段定义](../../DATASET.md)*
