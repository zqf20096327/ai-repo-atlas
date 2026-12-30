# HarnessRouter/harnessrouter

⭐ 4,849 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/HarnessRouter/harnessrouter) · [官网](https://harnessrouter.ai/) · 组织维护

**自托管的 agent harness 统一接口：一个 API 运行多个编码 agent**

面向把 agent 能力集成进自己产品的开发者：将 Codex、Claude Code、Hermes、DeepSeek Harness 等 36 个 harness 封装为可插拔后端，通过 OpenAI Responses 兼容的单个 API 提供任务启动、会话保持、流式进度、文件传输、任务取消、幂等重试与结构化错误。实现 Unified Harness Protocol（UHP），支持 W3C Trace Context 追踪与 vault 密钥引用及脱敏。以 Docker 镜像自托管（Community Edition，Apache-2.0），需自带 provider API key，不捆绑模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个 agent harness 通过一个 OpenAI Responses 兼容 API 调用，metadata.harness_id 切换
- 持久会话、SSE 流式进度、文件/产物、取消与幂等重试（Idempotency-Key）
- W3C Trace Context 追踪串联与 vault 密钥引用脱敏
- 实现 UHP 协议，Console 可视化控制台与自动 agent 配置生成

## 适用场景

- 产品后端通过一个 API 接入多个编码 agent harness 并按成本/延迟切换
- 自托管环境用自己的模型 key 跑 agent 任务，数据留在自有基础设施
- 为幻灯片、表格、仪表盘等知识工作功能提供可插拔 agent 后端

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Build agent products without handling harness engineering.** HarnessRouter is the infrastructure layer that turns
> L26: HarnessRouter implements the Unified Harness Protocol (UHP) and provides an OpenAI Responses-compatible API, handli

## 星数曲线

```mermaid
xychart-beta
    title "HarnessRouter/harnessrouter 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 4582 --> 4873
    line [4606, 4610, 4631, 4636, 4640, 4646, 4650, 4653, 4667, 4668, 4673, 4677, 4678, 4683, 4687, 4697, 4702, 4707, 4709, 4757, 4797, 4804, 4814, 4823, 4831, 4836, 4849]
```

2026-12-01 4,606 → 2026-12-30 4,849（+243）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d5618c3920cd` · [字段定义](../../DATASET.md)*
