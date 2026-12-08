# shuishuipingan/trae2api-hub

⭐ 110 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/shuishuipingan/trae2api-hub) · [官网](https://trae2api-hub-eybpg15659n.qoder.zone/) · 个人维护 · 中文 README

**自托管者的 Trae 双区多账号 OpenAI 兼容反代网关**

将 Trae 国际版与国内版的原生模型服务封装为 OpenAI 兼容 API 的自托管网关，提供 /v1/chat/completions、/v1/responses 与 /v1/messages 三种协议端点。机制上维护双区账号池（权重、冷却、自动轮换、会话亲和），支持按 Key 的模型白名单与日配额、额度预警与自动降级、配置备份恢复、版本一键更新，并内置 8 页签 Web 看板。限制：仅支持个人账号，企业版账号显式拒绝；可选 Qoder CN 上游需额外凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双区账号池：权重、冷却、失败重试、自动轮换与会话亲和
- OpenAI Chat Completions/Responses 与 Anthropic Messages 协议端点
- Key 级模型白名单（fnmatch 通配）、日请求/Token 配额
- 额度预警与自动降级，响应头 X-Trae-Degraded 标记

## 适用场景

- 给 Cursor、Claude Code 等客户端接入 Trae 双区账号
- 团队内按 Key 分配模型白名单与每日配额
- 额度耗尽时自动切换备用模型保持服务可用
- 通过看板监控各 Key 的 Token 用量与延迟

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Trae2API-Hub** 把 Trae **国际版**与**国内版**的原生模型服务封装成标准 **OpenAI 兼容 API**，支持 Chat Completions、Responses（Codex / Claude 
> L67: - OpenAI **Chat Completions**：`/v1/chat/completions`
> L78: - Docker Compose / GHCR 多架构镜像（amd64 + arm64）

## 星数曲线

```mermaid
xychart-beta
    title "shuishuipingan/trae2api-hub 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 29 --> 118
    line [36, 44, 46, 50, 52, 54, 56, 61, 64, 67, 72, 73, 78, 81, 84, 87, 92, 94, 99, 100, 105, 109, 110, 111, 110, 110]
```

2026-11-08 36 → 2026-12-08 110（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `0f3874a6140c` · [字段定义](../../DATASET.md)*
