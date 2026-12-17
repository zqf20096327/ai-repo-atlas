# OpenOSINT/OpenOSINT

⭐ 2,107 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/OpenOSINT/OpenOSINT) · [官网](https://openosint.tech) · 组织维护

**为调查员和安全研究者提供自然语言对话式 OSINT 查询 agent**

开源 OSINT agent，将 21 个公开来源查询工具封装在自然语言聊天界面之后，每个结论附工具调用出处。默认仅启用被动查询工具，接触目标的主动扫描需 --allow-active 显式开启。提供本地 Web UI（聊天、3D 地球、实体图谱）、REPL、暴露面评级报告，并可作为 MCP server 接入 Claude Code、Cursor 等客户端。uvx 一条命令即可运行，部分工具（Shodan、VirusTotal 等）需自备 API key，部分以本地二进制形式由用户自行安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个公开来源工具，默认仅被动查询，主动扫描需显式 opt-in
- 每条调查结论引用产生它的工具调用
- MCP server 与 Claude Code 插件双形态分发
- Web UI 含流式聊天、3D 新闻地球与 FollowTheMoney 实体图谱

## 适用场景

- 对域名或邮件发送方做被动暴露面检查并出具评级报告
- 在 Claude Code 中用自然语言发起 OSINT 调查
- 调查员整理公司线索并保留每个结论的来源
- 本地运行聊天、图谱与地球视图做实体关联分析

## 场景标签

`网络安全` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L2:  OpenOSINT is an open-source OSINT agent for investigators and security researchers: 21 public-source tools behind a
> L92: Agents and MCP clients are only offered tools that query third-party sources or compute locally. Anything that touc
> L136: Works in Claude Desktop, Claude Code, Cursor and any MCP client. Client configs

## 星数曲线

```mermaid
xychart-beta
    title "OpenOSINT/OpenOSINT 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1928 --> 2113
    line [1943, 1949, 1950, 1955, 1957, 1960, 1965, 1971, 1973, 1975, 1977, 1979, 2016, 2054, 2057, 2062, 2065, 2068, 2073, 2076, 2083, 2088, 2092, 2096, 2097, 2098]
```

2026-11-18 1,943 → 2026-12-17 2,098（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fe6f655086e3` · [字段定义](../../DATASET.md)*
