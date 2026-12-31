# theopenco/llmgateway

⭐ 1,801 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/theopenco/llmgateway) · [官网](https://llmgateway.io) · 组织维护

**统一 API 接口的 LLM 网关：路由、回退与成本追踪**

开源 LLM 网关：应用以 OpenAI 或 Anthropic 风格请求发送到网关，由网关路由到 chat、图像、视频、音频与嵌入模型，提供 drop-in 兼容 API、自动回退、每次响应的成本输出、用量分析、预算与限额。可使用托管版本或自托管；自托管通过统一容器运行完整栈（UI、API、网关、PostgreSQL、Redis），开发环境基于 Next.js、Node.js/pnpm 与 Docker Compose，含 Dashboard、Lounge、Worker、Prometheus 指标等组件。核心功能以 AGPLv3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 路由 chat/图像/视频/音频/嵌入模型请求
- drop-in 兼容：OpenAI SDK 仅改 base URL，Anthropic 客户端走 /v1/messages
- 自动回退、每响应成本输出、用量分析与预算限额
- Docker 一容器自托管完整栈，暴露 Prometheus 指标

## 适用场景

- 多模型请求统一入口并自动回退
- 统计各项目 API key 的用量与成本
- 设置预算与限额管控 LLM 支出
- 自托管网关管理团队推理流量

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Open-source gateway to route, fall back, and track the cost of every model request.
> L15:  Your app sends OpenAI or Anthropic style requests to LLM Gateway, which routes them to chat, image, video, audio a
> L146: |`apps/gateway`|API gateway that routes LLM requests|

## 星数曲线

```mermaid
xychart-beta
    title "theopenco/llmgateway 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1765 --> 1804
    line [1768, 1769, 1772, 1773, 1774, 1775, 1776, 1779, 1781, 1780, 1782, 1784, 1785, 1789, 1792, 1794, 1795, 1797, 1798, 1800, 1801]
```

2026-12-02 1,768 → 2026-12-31 1,801（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c6d52a952379` · [字段定义](../../DATASET.md)*
