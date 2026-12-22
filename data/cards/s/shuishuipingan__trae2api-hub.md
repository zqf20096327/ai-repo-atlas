# shuishuipingan/trae2api-hub

⭐ 129 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/shuishuipingan/trae2api-hub) · [官网](https://trae2api-hub-eybpg15659n.qoder.zone/) · 个人维护 · 中文 README

**面向 Trae 用户的 OpenAI 兼容多账号反代网关**

把 Trae 国际版与国内版的原生模型服务封装成 OpenAI 兼容 API（Chat Completions / Responses / Anthropic Messages），提供双区账号池、自动换区、模型目录、额度预警与自动降级、API Key 配额与模型白名单，并附带 8 页签 Web 监控看板。标准库实现、CN/INTL 推理链路零 pip 依赖，支持本机脚本、Docker Compose 与 GHCR 镜像部署。支持范围为 Trae 个人账号，Enterprise/SaaS 未接入。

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

- 双区账号池、自动换区与额度预警自动降级
- OpenAI/Anthropic 三种协议端点，兼容 Cursor、Claude Code、Codex 等客户端
- API Key 日配额、模型白名单与按 Key 用量看板
- 标准库实现零 pip 依赖，GHCR 多架构镜像

## 适用场景

- 把 Trae 账号统一为 OpenAI 兼容 API 供编程助手调用
- 多账号轮换与额度耗尽时自动切换备用模型
- 按 API Key 管理配额、白名单并查看用量趋势

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Trae2API-Hub** 把 Trae **国际版**与**国内版**的原生模型服务封装成标准 **OpenAI 兼容 API**，支持 Chat Completions、Responses（Codex / Claude 
> L67: - OpenAI **Chat Completions**：`/v1/chat/completions`
> L77: - 单进程、标准库实现，CN/INTL 推理链路零 pip 依赖

## 星数曲线

```mermaid
xychart-beta
    title "shuishuipingan/trae2api-hub 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 77 --> 133
    line [81, 84, 87, 92, 94, 99, 100, 105, 109, 110, 111, 110, 118, 119, 122, 125, 128, 129, 129]
```

2026-11-23 81 → 2026-12-22 129（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `5bcbbf08fbe0` · [字段定义](../../DATASET.md)*
