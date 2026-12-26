# stanGSA/ZhiMing

⭐ 239 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/stanGSA/ZhiMing) · [官网](https://zhiming.mom) · 个人维护 · 中文 README

**多 Agent 命理咨询应用与 MCP Server：LLM 输出逐项事实校验**

以 Python 从零手写的 LLM Agent 运行框架（不依赖 LangChain/LangGraph），内置六个确定性命理插件：塔罗、西洋占星、八字、五格姓名、解梦、每日运势。所有符号事实（星历经度、宫头、节气、干支、牌面）由确定性代码计算，LLM 仅负责综合叙述，其引用的每项事实与 ref_id 由代码逐条校验，不匹配即拒绝并重写。提供 single/multi 两种执行模式、令牌预算控制、危机表达安全边界，并可作为 MCP Server 供 Claude Desktop 调用。本地运行绑定 127.0.0.1，另有 Docker 部署方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性排盘 + 逐项事实校验，幻觉内容被拒绝重写
- single/multi 双模式：编排器并行调度最多 5 个领域专家
- 10 个确定性计算/查询工具经 stdio MCP 暴露，服务内零 LLM 调用
- 危机表达即时中止并呈现地区匹配的求助热线

## 适用场景

- 在线排八字、占星本命盘或抽塔罗并获得可核验的解读
- 作为 Claude Desktop 的 MCP Server 调用排盘工具
- 作为 Agent 工程事实校验机制的研究/评测对象

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: **ZhiMing** is a **framework-free LLM agent harness** written from scratch in Python (no LangChain, no LangGraph), 
> L20: **Every symbolic fact—ephemeris longitudes, house cusps, solar terms, stems/branches, and drawn cards—is computed b
> L64: `mcp_server/` exposes **10 deterministic calculation and lookup tools** over standard Model Context Protocol (MCP) 

## 星数曲线

```mermaid
xychart-beta
    title "stanGSA/ZhiMing 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 76 --> 253
    line [90, 91, 101, 105, 107, 108, 111, 151, 176, 188, 190, 193, 202, 206, 207, 225, 239]
```

2026-11-28 90 → 2026-12-26 239（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `82d73a80625e` · [字段定义](../../DATASET.md)*
