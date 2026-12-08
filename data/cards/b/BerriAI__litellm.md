# BerriAI/litellm

⭐ 64,695 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/BerriAI/litellm) · [官网](https://docs.litellm.ai/docs/) · 组织维护

**统一调用 100+ LLM API 的开源 AI 网关与 Python SDK**

以 OpenAI 格式提供对 100+ LLM 供应商的统一调用接口，可用作 Python SDK 直接集成，也可部署为代理服务器形式的集中式网关。功能覆盖虚拟密钥、费用追踪、负载均衡、护栏、管理面板、自动路由、A2A Agent 调用与 MCP 工具桥接。支持 Docker 等部署方式，另有企业版分层。基于 Rust core 与 Python SDK 实现，自称 P95 延迟 8ms（1k RPS 基准）。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,373 位贡献者
- 涨星:近 1 天 **+70**(自 20261016 起算)
- 安装:pypi 包 `dist` 月下载 929
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 以 OpenAI 格式统一调用 100+ LLM 供应商
- 提供 Python SDK 与可自托管的代理服务器（AI Gateway）两种使用形态
- 内置虚拟密钥、费用追踪、护栏、负载均衡与管理面板
- 支持 MCP 网关与 A2A Agent 协议调用

## 适用场景

- 为团队部署集中式 LLM 网关并统一管理密钥与费用
- 在不改代码的情况下切换不同 LLM 供应商
- 通过网关将 MCP 服务器工具接入任意模型
- 为多个模型请求配置自动路由与负载均衡

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L40: LiteLLM is an open source AI Gateway that gives you a single, unified interface to call 100+ LLM providers — OpenAI
> L42: Use it as a **Python SDK** for direct library integration, or deploy the **AI Gateway (Proxy Server)** as a central
> L103: ### AI Gateway (Proxy Server)

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/litellm 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 62744 --> 64787
    line [62914, 63062, 63122, 63188, 63220, 63255, 63304, 63361, 63438, 63500, 63556, 63622, 63671, 63712, 63779, 63910, 63972, 64039, 64081, 64126, 64213, 64324, 64425, 64504, 64545, 64617, 64617]
```

2026-11-08 62,914 → 2026-12-08 64,617（+1,703）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `a79f1301ab34` · [字段定义](../../DATASET.md)*
