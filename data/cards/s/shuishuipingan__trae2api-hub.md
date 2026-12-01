# shuishuipingan/trae2api-hub

⭐ 100 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/shuishuipingan/trae2api-hub) · [官网](https://trae2api-hub-eybpg15659n.qoder.zone/) · 个人维护 · 中文 README

**为自托管用户提供 Trae 双区多账号的 OpenAI 兼容网关**

将 Trae 国际版与国内版的原生模型服务封装为 OpenAI 兼容 API 的反向代理网关，支持 Chat Completions、Responses（Codex/Claude Code）与 Anthropic Messages 三种协议。核心机制包括：浏览器 OAuth 导入账号的双区账号池、按模型归属自动换区路由、API Key 级白名单与日配额、额度预警与自动降级，以及带 8 个页签的 Web 监控看板。标准库实现，CN/INTL 推理链路零 pip 依赖；国际版 1.0.0 起直连官方接口，不再依赖 Trae 桌面版。企业版账号未接入。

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
- API Key 治理：模型通配白名单、日配额、用量透视
- 额度预警 + 自动降级，响应头 X-Trae-Degraded 标记
- 玻璃拟态 Web 看板与配置一键备份/恢复

## 适用场景

- 把 Trae 账号封装成 OpenAI 兼容接口供 Cursor、Claude Code 等客户端调用
- 团队内分发受白名单与日配额约束的 API Key
- 管理多个 Trae 账号的额度并在耗尽时自动切换备用模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Trae2API-Hub** 把 Trae **国际版**与**国内版**的原生模型服务封装成标准 **OpenAI 兼容 API**，支持 Chat Completions、Responses（Codex / Claude 
> L67: - OpenAI **Chat Completions**：`/v1/chat/completions`
> L77: - 单进程、标准库实现，CN/INTL 推理链路零 pip 依赖

## 星数曲线

```mermaid
xychart-beta
    title "shuishuipingan/trae2api-hub 星数(近 26 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 8 --> 108
    line [23, 24, 25, 26, 16, 36, 44, 46, 50, 52, 54, 56, 61, 64, 67, 72, 73, 78, 81, 84, 87, 92, 94, 99, 100, 100]
```

2026-10-29 23 → 2026-12-01 100（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `b2be9e3bc4eb` · [字段定义](../../DATASET.md)*
