# theopenco/llmgateway

⭐ 1,785 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/theopenco/llmgateway) · [官网](https://llmgateway.io) · 组织维护

**统一 API 网关：路由、回退并追踪多提供商 LLM 请求**

开源 LLM 网关：应用以 OpenAI 或 Anthropic 风格请求发往网关，由其路由到聊天、图像、视频、音频与嵌入模型。提供 drop-in 兼容 API、自动回退、每次响应附带成本、用量分析、预算与限额；可使用托管版本或自托管。自托管以统一容器运行 UI、API、网关、PostgreSQL 与 Redis 全栈，也支持 Docker Compose 或 Kubernetes 部署。核心功能采用 AGPLv3 许可。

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

- OpenAI/Anthropic 风格兼容 API，改 base URL 即接入
- 自动回退、每次响应返回成本、用量分析、预算与限额
- 单容器自托管全栈（UI/API/网关/PostgreSQL/Redis）
- 支持聊天、图像、视频、音频与嵌入模型路由

## 适用场景

- 用一个统一 API 接入多家模型提供商
- 为 LLM 请求配置自动回退与成本追踪
- 统计与限制团队/应用的模型用量与预算
- 自托管网关管理组织内的模型调用

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Open-source gateway to route, fall back, and track the cost of every model request.
> L15:  Your app sends OpenAI or Anthropic style requests to LLM Gateway, which routes them to chat, image, video, audio a

## 星数曲线

```mermaid
xychart-beta
    title "theopenco/llmgateway 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1745 --> 1787
    line [1748, 1752, 1754, 1755, 1756, 1758, 1763, 1764, 1765, 1767, 1768, 1769, 1772, 1773, 1774, 1775, 1776, 1779, 1781, 1780, 1782, 1784, 1784]
```

2026-11-19 1,748 → 2026-12-19 1,784（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `43a85224566d` · [字段定义](../../DATASET.md)*
