# OpenOSINT/OpenOSINT

⭐ 2,164 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/OpenOSINT/OpenOSINT) · [官网](https://openosint.tech) · 组织维护

**面向调查者的开源 OSINT agent：自然语言驱动 22 个公开情报工具**

以自然语言界面驱动 22 个公开来源调查工具的开源 OSINT agent，面向调查人员与安全研究者。核心机制：工具以真实 Python 代码运行，执行结果在 AI 文本之前列出各项检查的状态；默认仅提供被动查询工具，触达目标的活动检测需 --allow-active 显式开启。可通过 uvx 直接运行、pip 安装或 docker compose 部署，并以 MCP server、Claude Code 插件和 Agent Skill 形式接入客户端；多数工具无需 API key，部分工具需自装 sherlock、holehe 等本地二进制。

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

- 22 个 OSINT 工具（DNS/WHOIS/RDAP/泄露查询/子域/用户名/电话等）
- MCP server 与 Claude Code 插件，兼容 Cursor 等客户端
- 默认被动模式，主动检测需 --allow-active 且不进入 MCP tools/list
- Web UI 含流式聊天、3D globe 与 FollowTheMoney 实体图

## 适用场景

- 用自然语言对邮箱/域名/用户名做被动开源情报调查
- 在 Claude Code 中生成附工具调用出处的调查报告
- 评估域名外部暴露面并获得 A-F 分级报告
- 通过 MCP 客户端集成 OSINT 查询能力

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  OpenOSINT is an open-source OSINT agent for investigators and security researchers: 22 public-source tools behind a
> L97: Tools run as real Python code. In the shell, `multi` and the web chat, code lists which checks ran, failed or did n
> L101: Agents and MCP clients are only offered tools that query third-party sources or compute locally. Anything that tou

## 星数曲线

```mermaid
xychart-beta
    title "OpenOSINT/OpenOSINT 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1961 --> 2182
    line [1979, 2016, 2054, 2057, 2062, 2065, 2068, 2073, 2076, 2083, 2088, 2092, 2096, 2097, 2098, 2107, 2110, 2115, 2117, 2122, 2124, 2131, 2138, 2146, 2149, 2164]
```

2026-12-01 1,979 → 2026-12-31 2,164（+185）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8f18ce607e7a` · [字段定义](../../DATASET.md)*
