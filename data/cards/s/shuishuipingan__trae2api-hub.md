# shuishuipingan/trae2api-hub

⭐ 110 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/shuishuipingan/trae2api-hub) · [官网](https://trae2api-hub-eybpg15659n.qoder.zone/) · 个人维护 · 中文 README

**为自托管用户提供 Trae 双区多账号的 OpenAI 兼容 API 网关**

把 Trae 国际版与国内版的原生模型服务封装为标准 OpenAI 兼容 API 的反向代理网关，支持 Chat Completions、Responses 与 Anthropic Messages 三种协议。核心机制：浏览器 OAuth 登录导入个人账号构成双区账号池，自动换区路由、权重轮换、失败重试与会话亲和；额度耗尽时按配置自动降级到备用模型；提供 API Key 治理（模型白名单、日配额、出口绑定）与图形化监控看板。限制：仅支持个人账号，企业版账号会显式报错；Docker 部署不支持容器内自更新。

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

- 双区多账号池：OAuth 登录、自动换区、冷却轮换与会话亲和
- 三种协议入口：OpenAI Chat Completions / Responses、Anthropic Messages
- API Key 级模型白名单、日配额与用量透视看板
- 单进程标准库实现，CN/INTL 推理链路零 pip 依赖

## 适用场景

- 把 Trae 账号的模型额度转接给 Cursor、Claude Code 等编程客户端
- 团队内统一发放 API Key 并按 Key 控制配额与可用模型
- 额度耗尽时自动切换备用模型，保持服务连续

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Trae2API-Hub** 把 Trae **国际版**与**国内版**的原生模型服务封装成标准 **OpenAI 兼容 API**，支持 Chat Completions、Responses（Codex / Claude 
> L51: - 多账号池、权重、启停、冷却、失败重试与自动轮换
> L67: - OpenAI **Chat Completions**：`/v1/chat/completions`

## 星数曲线

```mermaid
xychart-beta
    title "shuishuipingan/trae2api-hub 星数(近 25 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 38 --> 117
    line [44, 46, 50, 52, 54, 56, 61, 64, 67, 72, 73, 78, 81, 84, 87, 92, 94, 99, 100, 105, 109, 110, 111, 110, 110]
```

2026-11-10 44 → 2026-12-09 110（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `14f24643bc61` · [字段定义](../../DATASET.md)*
