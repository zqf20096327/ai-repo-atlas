# utkuozdemir/kapi

⭐ 5 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/utkuozdemir/kapi) · [官网](https://utkuozdemir.org/kapi) · 个人维护

**为共享本地 LLM 服务器提供多用户网关与排队管理**

kapi 是面向 homelab 和自托管环境的多用户 LLM 网关：部署在一台运行模型的机器前，为每位用户发放独立 key，模型内存不足时请求排队等待而非失败，支持访问级别、用量限制（如每 5 小时 30 分钟）、用户自助页面、使用统计（数据留在本机，不存储提示与回答）。兼容 OpenAI-compatible API 的上游服务器，单二进制运行，另有 API、CLI、MCP、Prometheus 指标与 Grafana 面板。维护者为业余时间维护的个人开发者，issue 响应可能较慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按内存容量排队与用户轮流机制，避免请求失败
- 每用户独立 key、访问级别与用量限制
- 聚合多台上游服务器的模型列表，同模型可互相接管
- Prometheus 指标、Grafana 面板及 API/CLI/MCP 自动化接口

## 适用场景

- 家庭服务器上多人共用一台本地 LLM 机器
- 限制各成员的算力使用时长
- 统一查看谁在使用哪个模型与用量统计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: Multi-user gateway for local LLMs, with a queue, access levels and usage limits.
> L12: `kapi` (*kapı*, Turkish for door) is made for homelabs and other self-hosted setups, where one machine runs the mod

## 星数曲线

```mermaid
xychart-beta
    title "utkuozdemir/kapi 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-25 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `228f294bffdb` · [字段定义](../../DATASET.md)*
