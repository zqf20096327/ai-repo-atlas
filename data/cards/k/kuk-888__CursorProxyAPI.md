# kuk-888/CursorProxyAPI

⭐ 3 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/kuk-888/CursorProxyAPI) · 个人维护 · 中文 README

**把 Cursor 账号转换为 OpenAI/Anthropic 接口的本地 API 网关**

基于 @cursor/sdk 的单进程网关，将 Cursor Pro/Ultra 的官方 API Key 转换为 OpenAI 与 Anthropic 双协议标准接口，供 Claude Code、Cline、Kilo Code 等编程客户端接入。提供多账号池三种负载均衡策略、额度耗尽自动切号熔断、SessionToken 一键导入、三级工具续跑引擎，以及零前端依赖的 Web 控制台管理子密钥、模型启停与用量日志。日志仅存元数据不存对话正文。@cursor/sdk 为专有依赖需用户自行本地拉取，README 声明仅限个人订阅者协议互通用途。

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

- OpenAI 与 Anthropic 双协议接口（/v1/chat/completions、/v1/messages 等）
- 多账号池三种负载均衡（quota-aware / least-busy / round-robin）与自动切号熔断
- 三级续跑引擎：工具挂起热续跑、Warm 前缀复用、无状态重放兜底
- Web 控制台管理子密钥、48+ 模型启停与配置热更新

## 适用场景

- 在 Claude Code、Cline 等客户端中通过 OpenAI/Anthropic 接口使用自己的 Cursor 订阅
- 团队/朋友间按子密钥分发受限额与模型白名单管控的调用凭证
- 通过网页控制台查看用量趋势、管理账号池与模型权限

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 基于 **`@cursor/sdk`** 构建的单进程、高性能 **OpenAI & Anthropic Claude 双协议 API 网关**。
> L9: 将 Cursor Pro / Ultra 官方 API Key (`crsr_...`) 转换为标准的 **OpenAI** 与 **Anthropic Claude** 接口，单进程运行、无数据库依赖，开箱接入主流 AI 编程助手
> L13: |**双协议接口**|OpenAI (`/v1/chat/completions`, `/v1/responses`, `/v1/models`) · Anthropic (`/v1/messages`, `/v1/message

## 星数曲线

```mermaid
xychart-beta
    title "kuk-888/CursorProxyAPI 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `8b5dcf48f15b` · [字段定义](../../DATASET.md)*
