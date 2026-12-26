# sreenathmmenon/llmswap

⭐ 36 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sreenathmmenon/llmswap) · [官网](https://llmswap.org) · 个人维护

**统一调用、切换与保护 15+ LLM 提供商的 Python SDK 与 CLI**

进程内运行的轻量 Python SDK 与 CLI，通过统一同步/异步接口调用 15+ 个 LLM 提供商与 MCP 工具，无需部署代理服务器。提供提供商自动 fallback、逻辑模型别名、Pydantic 结构化输出、多模型 Best Answer 合成、本地 Arena UI、shadow evals、OpenTelemetry GenAI span、出站 DLP 防火墙与 OS 沙箱化的 MCP 工具授权。核心仅 5 个依赖，MIT 许可、BYOK，要求 Python 3.11+，从 PyPI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个接口调用 15+ 提供商，支持自动 fallback 与 @flagship/@fast 等逻辑别名
- 原生 Pydantic JSON Schema 结构化输出与出站密钥/PII DLP 防火墙
- llmswap shadow 在自有数据集上验证模型切换前后的对等性
- guard_mcp_session() 三行封装零信任 MCP 授权与 OS 沙箱 stdio

## 适用场景

- 在多个 LLM 提供商之间切换与 fallback 而不重写代码
- 上线前用自有 JSONL 数据集回放验证模型替换是否对等
- 在进程内拦截并脱敏发往 API 的密钥与 PII
- 为 MCP 工具调用配置 deny-first 策略与 OS 级沙箱

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One lightweight Python SDK and CLI to call, swap, compare, and secure 15+ LLM providers and MCP tools in-process, 
> L11: A lightweight, in-process alternative to heavy wrapper frameworks and external LLM proxy gateways. Build, route, st

## 星数曲线

```mermaid
xychart-beta
    title "sreenathmmenon/llmswap 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-27 36 → 2026-12-26 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4e745791df64` · [字段定义](../../DATASET.md)*
