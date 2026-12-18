# respanai/respan-gateway

⭐ 1,533 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/respanai/respan-gateway) · [官网](https://respan.ai/ai-gateway) · 组织维护

**Rust 编写的 LLM 网关：一个端点接入多家 AI 提供商**

用 Rust 实现的开源 AI 网关，以单个二进制部署在用户代码与各家 AI API 之间，覆盖聊天、实时语音、图像、视频、语音、嵌入与工具调用。同一 SDK 经 base_url 指向网关即可调用 31 家内置提供商及任意 OpenAI 兼容端点；内置故障回退、重试、对冲请求与路由策略（first/cheapest/fastest 等），支持 MCP 服务器与 14 家内置工具厂商的服务端工具循环，Web UI 记录每次调用的成本、延迟与 token。插件以 Rust trait 提供，README 给出 p50 0.07ms 附加延迟、56,734/s 吞吐等基准数字。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 31 家内置提供商，另支持任意 OpenAI 兼容端点
- 回退、重试、对冲请求与 cheapest/fastest 等路由策略
- 服务端工具循环：MCP 服务器与 14 家内置工具厂商
- Web UI 内置观测：每次调用的成本、延迟、token 与链路追踪

## 适用场景

- 用现有 OpenAI/Anthropic SDK 调用任意已配置模型
- 为多提供商配置故障回退与降级路由
- 通过 MCP 或内置工具给普通聊天调用附加检索、浏览器等能力
- 统一记录 AI 调用的成本与延迟日志

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Respan Gateway** is an open-source AI gateway: a single Rust binary between
> L191: **Model providers**: 31 built in, plus any OpenAI-compatible endpoint. What each supports →
> L217: ||Respan Gateway|Bifrost|Portkey|LiteLLM (1 worker)|

## 星数曲线

```mermaid
xychart-beta
    title "respanai/respan-gateway 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 881 --> 1592
    line [940, 954, 964, 979, 995, 1019, 1061, 1079, 1099, 1119, 1140, 1160, 1190, 1215, 1238, 1254, 1276, 1313, 1412, 1419, 1426, 1438, 1459, 1485, 1503, 1533]
```

2026-11-19 940 → 2026-12-18 1,533（+593）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d8ed4a03b722` · [字段定义](../../DATASET.md)*
