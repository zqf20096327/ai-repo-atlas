# OpenOSINT/OpenOSINT

⭐ 2,131 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/OpenOSINT/OpenOSINT) · [官网](https://openosint.tech) · 组织维护

**面向调查者与安全研究员的开源 OSINT 智能体**

把 22 个公开来源查询工具（DNS/WHOIS/RDAP、泄露库、Shodan 等）封装在自然语言聊天、CLI、Web UI 与 MCP server 之后；默认仅启用被动查询，主动接触目标需 --allow-active 显式开启。工具以真实 Python 代码执行，AI 文本前先列出各检查运行情况；agent skill 要求每条发现引用其工具调用来源。启动无需 API key，部分工具需第三方 key；提供 pip/uvx 安装与 docker compose 部署。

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

- 22 个公开来源工具经自然语言接口调用，多数无需 key
- 默认被动模式：接触目标的工具需 --allow-active 且不出现在 MCP tools/list
- MCP server 与 Claude Code 插件，兼容 Cursor 等客户端
- FollowTheMoney 实体图谱与 statement 级来源追溯

## 适用场景

- 对可疑发件邮箱做被动来源核查并给出带出处的判定
- 以自然语言批量查询域名注册、DNS 与暴露面信息
- 在 Claude Code / MCP 客户端中直接调用 OSINT 工具链

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  OpenOSINT is an open-source OSINT agent for investigators and security researchers: 22 public-source tools behind a
> L26: # Or one direct check, no AI involved. --allow-active lets it contact the domain (TLS, headers)
> L97: Tools run as real Python code. In the shell, `multi` and the web chat, code lists which checks ran, failed or did n

## 星数曲线

```mermaid
xychart-beta
    title "OpenOSINT/OpenOSINT 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1950 --> 2139
    line [1965, 1971, 1973, 1975, 1977, 1979, 2016, 2054, 2057, 2062, 2065, 2068, 2073, 2076, 2083, 2088, 2092, 2096, 2097, 2098, 2107, 2110, 2115, 2117, 2122, 2124, 2124]
```

2026-11-25 1,965 → 2026-12-24 2,124（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `88fa3b670338` · [字段定义](../../DATASET.md)*
