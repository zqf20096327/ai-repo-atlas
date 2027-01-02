# avinashdesireddy/conf-tldr

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/avinashdesireddy/conf-tldr) · 个人维护

**KubeCon 等 AI 演讲摘要数据集，可经 MCP 供 agent 查询**

以会议演讲为单位的摘要数据集仓库：收录 KubeCon + CloudNativeCon NA 2026 的 AI 相关演讲，按推理、可观测性与成本、Agentic、安全、GPU 调度分类，每条含要点、演讲者给出的数字、开放问题及幻灯片与开源项目链接，并附 YouTube 链接定位。使用方式三种：阅读摘要页、经 GitMCP 以 MCP 接入 agent 客户端查询、直接加载 JSONL 数据与 JSON Schema。摘要为 AI 辅助生成，作者请求发现错误时提交 issue；代码 Apache 2.0，摘要与数据 CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 演讲按 Inference/Agentic/安全/GPU 调度等主题分类组织
- 经 GitMCP 提供 MCP 接入，无需安装、无需 token，llms.txt 供 agent 发现
- 数据以 JSONL 提供，附 JSON Schema 便于自建工具与分析
- 摘要与视频原文可对照核验

## 适用场景

- 快速了解某场会议中 KV cache 路由等主题的演讲结论
- 让 AI agent 跨多场演讲回答问题并核对出处
- 比较不同演讲中的架构思路再做设计选型
- 错过会议后按主题补课

## 场景标签

 · 领域:开发者知识/会议内容聚合

## 证据(README 行号)

> L7: Conferences post far more talks than anyone has time to watch. Talk Radar picks the AI talks that matter and summari
> L110: Every summary is available over MCP through GitMCP. There is nothing to install and no token is needed. `llms.txt`
> L129: Every talk is also in `data/<series>/<edition>/talks.jsonl`, one JSON object per line. See `schema/talk.schema.jso

## 星数曲线

```mermaid
xychart-beta
    title "avinashdesireddy/conf-tldr 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-19 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d150ca00ace9` · [字段定义](../../DATASET.md)*
