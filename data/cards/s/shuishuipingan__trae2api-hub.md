# shuishuipingan/trae2api-hub

⭐ 146 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/shuishuipingan/trae2api-hub) · [官网](https://trae2api-hub-eybpg15659n.qoder.zone/) · 个人维护 · 中文 README

**把 Trae 国际/国内版模型封装成 OpenAI 兼容 API 的多账号网关**

将 Trae 国际版与国内版的原生模型服务封装为 OpenAI 兼容 API（Chat Completions、Responses、Anthropic Messages），供 Cursor、Claude Code、Codex、OpenAI SDK 等客户端接入。核心机制包括：双区账号池与自动换区路由、浏览器 OAuth 登录导入凭证、额度快照与预警及自动降级到备用模型、API Key 级模型白名单与日配额、玻璃拟态 Web 监控看板（8 页签）。单进程标准库实现，CN/INTL 推理链路无 pip 依赖；国内版/国际版仅支持个人账号，企业账号明确报错不支持。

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

- 双区账号池：多账号、权重、冷却、失败重试与自动轮换
- OpenAI Chat Completions / Responses / Anthropic Messages 三协议端点
- 额度预警与自动降级，响应头 X-Trae-Degraded 标记
- API Key 级模型白名单（fnmatch 通配）与日配额，配 Web 看板

## 适用场景

- 给 Cursor/Cline 等客户端配置 Trae 账号的统一 API 入口
- 多个 Trae 账号池化管理并按 Key 分配配额与模型权限
- 免费额度用尽时自动切换备用模型保证服务连续

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Trae2API-Hub** 把 Trae **国际版**与**国内版**的原生模型服务封装成标准 **OpenAI 兼容 API**，支持 Chat Completions、Responses（Codex / Claude 
> L67: - OpenAI **Chat Completions**：`/v1/chat/completions`
> L78: - Docker Compose / GHCR 多架构镜像（amd64 + arm64）

## 星数曲线

```mermaid
xychart-beta
    title "shuishuipingan/trae2api-hub 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 87 --> 151
    line [92, 94, 99, 100, 105, 109, 110, 111, 110, 118, 119, 122, 125, 128, 129, 137, 142, 145, 146]
```

2026-11-27 92 → 2026-12-26 146（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `033100e8f108` · [字段定义](../../DATASET.md)*
