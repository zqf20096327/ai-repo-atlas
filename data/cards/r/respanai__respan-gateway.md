# respanai/respan-gateway

⭐ 1,626 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/respanai/respan-gateway) · [官网](https://respan.ai/ai-gateway) · 组织维护

**Rust 编写的开源 LLM 网关：一个端点接入各家 AI API**

以单个 Rust 二进制形式部署在用户代码与各 AI API 之间，提供聊天、实时语音、图像、视频、语音、嵌入、分割与工具调用的统一转发，兼容 OpenAI/Anthropic/Gemini 等既有 SDK，双向翻译请求格式。内置失败回退、重试、对冲请求、服务端工具循环（MCP 与内置工具）、插件扩展（单 trait 四个钩子）以及记录成本/延迟/token 的 Web UI。37 个内置模型提供商，另支持任意 OpenAI 兼容端点；同一网关由 Respan 以托管服务运行。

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

- 单二进制网关，翻译 OpenAI/Anthropic/Gemini 三类 SDK 格式并可互调任意聊天模型
- 内置回退、重试、对冲请求与按 first/cheapest/fastest 等策略选路
- 服务端运行 MCP 工具循环，附 14 个内置工具厂商
- Web UI 记录每次调用的成本、延迟与 token

## 适用场景

- 不改代码地让现有 SDK 调用其他提供商的模型
- 为多提供商配置故障回退与对冲请求
- 把 web 搜索、浏览器、沙箱等工具通过 MCP 提供给任意模型
- 集中记录并查看所有 LLM 调用的成本与延迟

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Respan Gateway** is an open-source AI gateway: a single Rust binary between
> L24: Point the SDK you already use at it, and call any of them, with fallback, tools

## 星数曲线

```mermaid
xychart-beta
    title "respanai/respan-gateway 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1005 --> 1682
    line [1061, 1079, 1099, 1119, 1140, 1160, 1190, 1215, 1238, 1254, 1276, 1313, 1412, 1419, 1426, 1438, 1459, 1485, 1503, 1533, 1550, 1567, 1585, 1614, 1622, 1623, 1626]
```

2026-11-26 1,061 → 2026-12-25 1,626（+565）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bb698e30cbaa` · [字段定义](../../DATASET.md)*
