# AIAgentAndy/DeepAA

⭐ 119 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AIAgentAndy/DeepAA) · [官网](https://deepaa.dev) · 个人维护 · 中文 README

**本地运行的 AI Agent 网关与可观测分析工具**

本地运行的 AI Agent 网关与可观测工具：统一管理模型供应商、模型、密钥与 Agent 配置，通过网关接入编码 Agent 后追踪任务、轮次与步骤级的调用链路，将提示词、模型输出、工具交互与 Token 费用关联到具体请求，并拆解输入/缓存/输出的计算依据；盘点各 Agent 本机的 Skills、MCP 服务与工具，支持跨 Agent 对比与同步；支持模型故障转移与供应商余额查看。当前集成 5 种编码 Agent，支持 macOS 与 Windows，数据仅存本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接入官方模型商与中转站，集中管理供应商、模型与密钥
- Session→Thread→Turn→Step 调用链追踪与逐请求成本拆解
- 盘点各 Agent 本机的 Skills、MCP 服务与工具，支持跨 Agent 同步
- 模型级有序故障转移，降低通道异常影响

## 适用场景

- 同时使用多个编码 Agent 时统一接入与记录调用
- 分析各 Agent 的 Token 用量与费用构成
- 核对套餐订阅与中转站的账单计算
- 在不同 Agent 间对比并同步 Skills 与 MCP 配置

## 场景标签

`模型网关` `LLM 可观测性` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: DeepAA（Deep Agent Analytics）是开源免费、本地运行的 **AI Agent 网关与可观测分析工具**。它统一管理模型供应商、模型、密钥与 Agent 配置，追踪 Agent 与模型之间的调用链路，把用量、费
> L29: 当前已集成 **Codex、Claude Code、OpenCode、DeepSeek Harness、ZCode** 五种编码 Agent。可接入官方模型服务、套餐与订阅，以及聚合服务和自定义中转站；可用组合取决于协议、模型能力
> L62: 当前支持 **macOS 和 Windows**。

## 星数曲线

```mermaid
xychart-beta
    title "AIAgentAndy/DeepAA 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 97 --> 121
    line [109, 110, 111, 99, 100, 109, 107, 108, 114, 115, 116, 117, 119, 119]
```

2026-12-02 109 → 2027-01-01 119（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `e433af81cd04` · [字段定义](../../DATASET.md)*
