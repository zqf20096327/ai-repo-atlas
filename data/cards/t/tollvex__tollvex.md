# tollvex/tollvex

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/tollvex/tollvex) · [官网](https://tollvex.com) · 个人维护

**为 AI agent 提供一把 key 接入 246 个工具与量子计算机的 API 网关**

Tollvex 是一个聚合 API 网关：把天气、地图、科研检索、政府记录、网络搜索、AI 模型与 IBM 量子计算机统一到一个 key、一种格式的接口后面，通过 MCP 或 REST 调用。agent 侧只见 5 个 MCP 工具，按需搜索目录加载具体工具；每个回答标注来源与许可，失败调用不计入配额，免费账户每天 1,000 次工具调用和 $0.30 的 AI 用量。服务端为 Next.js 应用运行在 Cloudflare Workers 上，可自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 key 接入 246 个工具、14 个 AI 模型与 IBM 量子硬件
- MCP 客户端只见 5 个工具，按需搜索目录加载，控制上下文长度
- 量子工具 quantum.run 将电路发送到 IBM 量子处理器执行
- 每个回答标注来源与许可，失败调用不计入配额

## 适用场景

- 让 agent 通过一个接口调用天气、科研、政府数据等多种外部源
- 在真实 IBM 量子计算机上运行小规模量子电路
- 以 OpenAI 兼容端点统一调用多个 AI 模型
- 自托管一份属于自己的 agent 工具网关

## 场景标签

`模型网关` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L8:  Give your AI agent 246 tools, 14 models and a real quantum computer. One key, free, over MCP or REST.
> L17: An agent is only as useful as what it can reach. Normally every source means another account, another key and anoth
> L126: **AI models** sit behind one endpoint that follows the OpenAI format: set `base_url` to `https://tollvex.com/api/v
> L140:  Your agent calls Tollvex over MCP or REST. Tollvex checks the key, finds the tool, checks the input, runs it, cre

## 星数曲线

```mermaid
xychart-beta
    title "tollvex/tollvex 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `a4308379beb5` · [字段定义](../../DATASET.md)*
