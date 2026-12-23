# OpenOSINT/OpenOSINT

⭐ 2,124 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/OpenOSINT/OpenOSINT) · [官网](https://openosint.tech) · 组织维护

**OSINT agent：21+工具以自然语言对话调用，附 MCP server**

面向调查人员与安全研究员的开源 OSINT agent，将 DNS/WHOIS/泄露查询、用户名与邮箱侦察等 22 个公开来源工具置于自然语言界面之后，提供 CLI、REPL、带 3D 地球与实体图谱的 Web UI。默认仅被动查询，主动接触目标的工具需 --allow-active 显式开启且不进入 MCP tools/list。每个发现要求标注所来源的工具调用（由 agent skill 约定，无强制）。通过 uvx/pip 运行，多数工具无需 API key， sherlock/holehe 等需自行安装本地二进制。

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

- 22 个 OSINT 工具经自然语言界面与 MCP server 暴露
- 默认被动查询，主动工具需 --allow-active 且不出现在 MCP tools/list
- Web UI 提供流式聊天、3D 新闻地球与 FollowTheMoney 实体图谱
- 可在 Claude Code 以插件形式安装，或经 MCP 接入任意客户端

## 适用场景

- 对邮箱、域名、用户名做来源可溯的被动情报查询
- 给域名做 A–F 级外部暴露（邮件认证/TLS/响应头）评分
- 通过 Claude Code 或 Cursor 等 MCP 客户端调用 OSINT 工具

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  OpenOSINT is an open-source OSINT agent for investigators and security researchers: 22 public-source tools behind a
> L102: Agents and MCP clients are only offered tools that query third-party sources or compute locally. Anything that tou

## 星数曲线

```mermaid
xychart-beta
    title "OpenOSINT/OpenOSINT 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1944 --> 2140
    line [1960, 1965, 1971, 1973, 1975, 1977, 1979, 2016, 2054, 2057, 2062, 2065, 2068, 2073, 2076, 2083, 2088, 2092, 2096, 2097, 2098, 2107, 2110, 2115, 2117, 2122, 2124]
```

2026-11-24 1,960 → 2026-12-23 2,124（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c74f1f58cdfc` · [字段定义](../../DATASET.md)*
