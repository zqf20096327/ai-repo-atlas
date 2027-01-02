# shuishuipingan/trae2api-hub

⭐ 155 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/shuishuipingan/trae2api-hub) · [官网](https://trae2api-hub-eybpg15659n.qoder.zone/) · 个人维护 · 中文 README

**把 Trae 双区多账号模型服务封装为 OpenAI 兼容 API 的网关**

反向代理网关：将 Trae 国际版与国内版的模型服务封装为 OpenAI Chat Completions、Responses 及 Anthropic Messages 接口，提供双区账号池、自动换区、模型目录、流式推理与工具调用。API Key 治理含模型白名单、日配额与用量透视；额度耗尽可自动降级到备用模型。单进程标准库实现，推理链路零 pip 依赖，提供 Docker/GHCR 镜像与 Web 监控看板。面向需要统一接入 Trae 账号的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双区账号池：多账号、权重、冷却、失败重试与自动轮换
- OpenAI Chat Completions / Responses / Anthropic Messages 三协议接口
- API Key 级模型白名单、日配额与用量透视
- 额度预警 + 自动降级与 Web 监控看板

## 适用场景

- 为多个客户端统一暴露 Trae 双区模型账号
- 按 Key 分配模型白名单与日配额管理用量
- 额度耗尽时自动切换备用模型保持服务可用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Trae2API-Hub** 把 Trae **国际版**与**国内版**的原生模型服务封装成标准 **OpenAI 兼容 API**，支持 Chat Completions、Responses（Codex / Claude 
> L67: - OpenAI **Chat Completions**：`/v1/chat/completions`
> L77: - 单进程、标准库实现，CN/INTL 推理链路零 pip 依赖

## 星数曲线

```mermaid
xychart-beta
    title "shuishuipingan/trae2api-hub 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 100 --> 160
    line [105, 109, 110, 111, 110, 118, 119, 122, 125, 128, 129, 137, 142, 145, 146, 149, 150, 154, 155, 155]
```

2026-12-03 105 → 2027-01-02 155（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a9550ff053d5` · [字段定义](../../DATASET.md)*
