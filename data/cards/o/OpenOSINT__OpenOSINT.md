# OpenOSINT/OpenOSINT

⭐ 2,115 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/OpenOSINT/OpenOSINT) · [官网](https://openosint.tech) · 组织维护

**给调查员和安全研究者的自然语言 OSINT agent，整合 21 个公开来源工具**

开源 OSINT agent，将 21 个公开情报工具（DNS/WHOIS/RDAP、泄露查询、Shodan、VirusTotal、sherlock/holehe 等）置于自然语言聊天、CLI、Web UI（含 3D 地球与实体图谱）和 MCP server 之后。默认仅启用被动查询，主动接触目标的工具需 --allow-active 显式开启。依赖 uv/Python 3.10+ 运行，部分工具需用户自行安装本地二进制或配置第三方 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个公开来源工具，可经自然语言聊天、CLI、Web UI 或 MCP 调用
- 默认被动模式：主动检查需 --allow-active 且不出现在 MCP tools/list
- 提供 Claude Code 插件与 MCP server，兼容 Cursor 等 MCP 客户端
- FindTheMoney 实体图谱带 statement 级溯源与 same_as 审核队列

## 适用场景

- 用自然语言对邮箱、域名或公司做被动开源情报核查
- 通过 Claude Code / Cursor 等客户端以 MCP 方式调用 OSINT 工具
- 生成带评分的外部暴露报告（邮件认证、TLS、安全头）
- 在 Web UI 中以图谱和 3D 地球追踪调查对象

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  OpenOSINT is an open-source OSINT agent for investigators and security researchers: 21 public-source tools behind a
> L92: Agents and MCP clients are only offered tools that query third-party sources or compute locally. Anything that touc

## 星数曲线

```mermaid
xychart-beta
    title "OpenOSINT/OpenOSINT 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1934 --> 2126
    line [1950, 1955, 1957, 1960, 1965, 1971, 1973, 1975, 1977, 1979, 2016, 2054, 2057, 2062, 2065, 2068, 2073, 2076, 2083, 2088, 2092, 2096, 2097, 2098, 2107, 2110]
```

2026-11-20 1,950 → 2026-12-19 2,110（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e836972bdeb1` · [字段定义](../../DATASET.md)*
