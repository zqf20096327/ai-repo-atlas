# HarnessRouter/harnessrouter

⭐ 4,667 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/HarnessRouter/harnessrouter) · [官网](https://harnessrouter.ai/) · 组织维护

**为开发者把多类 agent harness 统一成一个自托管 API 的基础设施层**

自托管的 agent harness 统一接口：将 Codex、Claude Code、Hermes 等 34 种 harness 封装为可插拔后端，实现 Unified Harness Protocol（UHP），并提供 OpenAI Responses 兼容 API。支持持久会话、流式进度、文件传输、任务取消、幂等重试与结构化错误。通过 Docker 单命令部署，需自带模型 provider API key（无内置模型），支持 W3C Trace Context 链路关联与密钥引用/脱敏机制。面向要把 agent 能力嵌入产品后端的开发者。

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

- 34 种 agent harness（Codex、Claude Code、Hermes 等）经统一协议接入一个 API
- OpenAI Responses 兼容接口，metadata.harness_id 切换 harness
- 持久会话、流式 SSE、文件上传/产出、任务取消与幂等重试（Idempotency-Key）
- W3C Trace Context 透传与 vault 密钥引用及其在输出/追踪中的脱敏

## 适用场景

- 在产品后端通过一个 API 调用多种 coding agent 执行任务
- 同一任务在不同 harness×模型配置间切换以控制成本与延迟
- 构建幻灯片、表格处理、仪表盘、视频等 agent 驱动功能（Starter Kits）
- 在自有基础设施上自托管运行 agent 任务并接入自有模型 key

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **Build agent products without handling harness engineering.** HarnessRouter is the infrastructure layer that turns
> L26: HarnessRouter implements the Unified Harness Protocol (UHP) and provides an OpenAI Responses-compatible API, handli
> L34: **34 harness bases today:** Codex, Claude Code, Hermes, Pi, DeepSeek Harness, OpenCode, Kilo Code, Qwen Code, Gemin

## 星数曲线

```mermaid
xychart-beta
    title "HarnessRouter/harnessrouter 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4310 --> 4699
    line [4342, 4353, 4360, 4363, 4372, 4374, 4380, 4390, 4394, 4400, 4407, 4472, 4519, 4559, 4583, 4589, 4606, 4610, 4631, 4636, 4640, 4646, 4650, 4653, 4667, 4667]
```

2026-11-12 4,342 → 2026-12-11 4,667（+325）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `01d2d5bfe123` · [字段定义](../../DATASET.md)*
