# realMatthewhsu/folkbench-mcp

⭐ 398 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/realMatthewhsu/folkbench-mcp) · [官网](https://folkbench.com) · 组织维护 · 中文 README

**MCP 服务器：让 AI 编程助手查询中转站实测评测与价格数据**

Folkbench MCP 是一个零依赖的本地 Model Context Protocol 服务器，内置 8 个只读工具与 3 个 Agent Skills，将 Claude Code、Codex、Cursor、VS Code 接到 Folkbench 每日实测数据上。Agent 可按需查询日报、模型排名、对比 2–5 家中转站分组、按 token 用量计算费用、查直连探针（降智检测）记录并检索研究报告，结果附归档版本与来源链接。运行需 Node.js 22.18+/24 LTS 与 Folkbench MCP 密钥；首期免费，额度 30 次/分、500 次/天。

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

- 8 个只读 MCP 工具：日报、排名、对比、报价、探针、内容检索
- 3 个 Agent Skills：日报波动排查、按量比价、研究引用
- 零第三方依赖，纯 Node.js 直跑 src/server.ts，无需构建
- 严格只读，不代发推理请求；用户模型 API Key 不经过本服务

## 适用场景

- 按真实 token 用量对比多家 GPT/Claude 中转站的总费用
- 查询中转站可用率、稳定性、首字延迟排行榜
- 检查所用线路的直连探针与降智检测记录
- 在编程助手中检索 Folkbench 研究报告并附可核验引用

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: Folkbench MCP 是一个轻量、零依赖的本地 **Model Context Protocol (MCP) 服务器**（内置 **8 个只读工具**），配套 **3 个开箱即用的 Agent Skills**，把 **Cl
> L39: **Folkbench MCP 补齐的正是这块实时数据缺口**：它把 Folkbench 每日实测的可用率、稳定性、延迟、分组报价、直连探针和研究报告，封装成 **8 个结构化只读工具**，让你的编程助手直接按需调用。
> L146: 接入后客户端会自动发现以下 8 个工具，Agent 会按你的问题自行组合调用：

## 星数曲线

```mermaid
xychart-beta
    title "realMatthewhsu/folkbench-mcp 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 82 --> 426
    line [110, 240, 398, 398]
```

2026-12-26 110 → 2026-12-29 398（+288）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f7fc8999cc21` · [字段定义](../../DATASET.md)*
