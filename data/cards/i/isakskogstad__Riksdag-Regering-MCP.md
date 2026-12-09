# isakskogstad/Riksdag-Regering-MCP

⭐ 31 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/isakskogstad/Riksdag-Regering-MCP) · [官网](https://github.com/KSAklfszf921/Riksdag-Regering-MCP) · 个人维护

**让 AI 助手查询瑞典议会与政府公开数据的 MCP 服务器**

一个 MCP 服务器，为 AI 助手提供瑞典议会与政府开放数据的检索与读取能力，覆盖动议、提案、表决、发言、议员、日程、新闻稿、SOU 报告等 13 个工具。无需 API 密钥，只读不改。提供两种使用方式：托管服务器（Streamable HTTP）或本地 npx 运行，附带 Claude/ChatGPT/Cursor/VS Code 等客户端的接入配置说明；政府数据经 g0v.se 镜像，每日更新一次。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个工具覆盖议会文档、议员、表决、发言、日程与政府文档
- 托管服务器无需安装，本地支持 npx 与 Docker 运行
- 无需 API 密钥，只读访问，长文本按 offset 分段返回
- 提供立法流程链追踪工具（directive→SOU→ proposition→决议）

## 适用场景

- 查询瑞典政党在预算表决中的投票情况
- 追踪一项立法议题从委员会指令到议会决议的全过程
- 检索政府近期的学校政策文件与新闻稿
- 查询议会委员会成员与本周议程

## 场景标签

 · 领域:政府开放数据/LLM 工具接入

## 证据(README 行号)

> L9: En MCP-server som låter AI-assistenter söka och läsa öppna data från Sveriges riksdag och regering: motioner, propos
> L11: _An MCP server that gives AI assistants access to open data from the Swedish Parliament (Riksdagen) and the Governm
> L148: npx -y @isak.skogstad/riksdag-regering-mcp --http

## 星数曲线

```mermaid
xychart-beta
    title "isakskogstad/Riksdag-Regering-MCP 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-30", "2026-12-09"]
    y-axis "stars" 30 --> 33
    line [32, 31, 31]
```

2026-11-10 32 → 2026-12-09 31（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `012f9e067a67` · [字段定义](../../DATASET.md)*
