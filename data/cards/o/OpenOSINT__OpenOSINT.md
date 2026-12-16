# OpenOSINT/OpenOSINT

⭐ 2,097 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/OpenOSINT/OpenOSINT) · [官网](https://openosint.tech) · 组织维护

**为调查者提供自然语言对话式开源情报（OSINT）查询工具**

开源 OSINT agent，将 21 个公开来源查询工具（DNS/RDAP/WHOIS、泄露数据、用户名跨平台搜索、子域名枚举等）封装在自然语言聊天接口之后，每条结论附带产生它的工具调用出处。默认仅启用被动查询，主动接触目标的工具需 --allow-active 显式开启；多数工具无需 API key 即可启动。以 PyPI 包分发，提供 Web UI（聊天/3D 地球/实体图谱）、REPL、MCP server 与 Claude Code 插件，部分工具（sherlock、holehe 等）需自行安装本地二进制。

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

- 21 个公开来源查询工具，每条发现引用产生它的调用
- 被动模式默认开启，主动工具需 --allow-active 且不出现在 MCP tools/list
- MCP server 与 Claude Code 插件，兼容 Cursor 等客户端
- Web UI 提供流式聊天、新闻地球与 FollowTheMoney 实体图谱

## 适用场景

- 对域名或邮件发送方做一次性暴露面检查
- 调查员整理公司关联信息并生成带出处的报告
- 通过 Claude Code 等客户端用自然语言驱动 OSINT 工具

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  OpenOSINT is an open-source OSINT agent for investigators and security researchers: 21 public-source tools behind a
> L84: Agents and MCP clients are only offered tools that query third-party sources or compute locally. Anything that touc
> L95: claude mcp add openosint -- uvx --from openosint openosint-mcp

## 星数曲线

```mermaid
xychart-beta
    title "OpenOSINT/OpenOSINT 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1926 --> 2112
    line [1941, 1943, 1949, 1950, 1955, 1957, 1960, 1965, 1971, 1973, 1975, 1977, 1979, 2016, 2054, 2057, 2062, 2065, 2068, 2073, 2076, 2083, 2088, 2092, 2096, 2097]
```

2026-11-17 1,941 → 2026-12-16 2,097（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `130e5fa5f702` · [字段定义](../../DATASET.md)*
