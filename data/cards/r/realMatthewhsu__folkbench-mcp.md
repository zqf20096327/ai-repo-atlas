# realMatthewhsu/folkbench-mcp

⭐ 1,058 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/realMatthewhsu/folkbench-mcp) · [官网](https://folkbench.com) · 个人维护 · 中文 README

**让编程助手实时查询 API 中转站实测榜单的 MCP 服务器**

一个零依赖的本地 MCP 服务器（stdio/JSON-RPC），内置 10 个只读工具与 3 个 Agent Skills，接入 Folkbench 的每日 API 中转站实测数据。Agent 可在对话中查询模型可用率、稳定性、首字延迟、分组报价与防降智探针记录，按真实 token 用量估算总费用，输出附归档版本号与来源链接。支持免登录远程 MCP 端点（限流 1 次/60 分钟）或本地密钥客户端（500 次/天）。仅读取已发布公开数据，不代发推理请求。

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

- 10 个只读 MCP 工具：日报、选站、榜单对比、报价、探针与内容检索
- 3 个 Agent Skills（日报波动排查、按量比价、研究引用）可通过 npx 一键安装
- 对比 2–5 家中转站并按真实 token 用量核算费用，附归档快照版本可溯源
- 零第三方依赖：Node.js 22.18+/24 LTS 直跑，无需 npm install 与构建

## 适用场景

- 在 Claude Code/Codex/Cursor 里按可用率和延迟为中转站排名选型
- 按每日 token 用量对比两家站的 API 价格与总费用
- 查询中转站分组是否有降智探针记录及其检测时间

## 场景标签

 · 领域:LLM 基础设施/选型评测

## 证据(README 行号)

> L56: Folkbench MCP 是一个轻量、零依赖的本地 **Model Context Protocol (MCP) 服务器**（内置 **10 个只读工具**），配套 **3 个开箱即用的 Agent Skills**，把 **C
> L67: - **零第三方依赖**：纯 Node.js（22.18+ / 24 LTS）直跑 `src/server.ts`，不用 `npm install`、不用构建。

## 星数曲线

```mermaid
xychart-beta
    title "realMatthewhsu/folkbench-mcp 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 1152
    line [110, 240, 398, 767, 962, 1058, 1058]
```

2026-12-26 110 → 2027-01-02 1,058（+948）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c85bd88ff3a1` · [字段定义](../../DATASET.md)*
