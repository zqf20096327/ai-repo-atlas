# OpenOSINT/OpenOSINT

⭐ 2,122 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/OpenOSINT/OpenOSINT) · [官网](https://openosint.tech) · 组织维护

**面向调查员与安全研究者的自然语言 OSINT agent 工具**

将 22 个公开来源查询工具（DNS/WHOIS/RDAP、泄露库、子域名、用户名搜索等）统一放在自然语言 agent 界面之后，提供 web UI（聊天、3D 地球、实体图）、REPL、MCP server 与 Claude Code 插件四种使用方式。默认仅启用被动查询，触及目标的主动扫描需 --allow-active 显式开启。无 API key 即可启动；部分工具（Shodan、VirusTotal 等）需自备 key，sherlock/holehe/sublist3r/phoneinfoga 需自行安装本地二进制。限制：自我声明模块数量少于 SpiderFoot。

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

- 22 个 OSINT 查询工具接入自然语言 agent 与 MCP server
- 默认被动模式，主动接触目标需 --allow-active 并从 MCP tools/list 中隐藏
- 实体图采用 FollowTheMoney 格式并带 statement 级溯源与 same_as 审核队列
- 提供 uvx 一条命令启动的本地 web 应用与 Docker compose 部署

## 适用场景

- 通过对话对域名、邮箱、用户名做被动开源情报调查
- 用 Claude Code 或其他 MCP 客户端调用 OSINT 查询工具
- 对自有域名生成外部暴露面评分报告（A-F 等级）
- 在 web UI 中以图谱和 3D 地球视角追踪调查线索

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  OpenOSINT is an open-source OSINT agent for investigators and security researchers: 22 public-source tools behind a
> L90: Tools run as real Python code. In the shell, `multi` and the web chat, code lists which checks ran, failed or did n

## 星数曲线

```mermaid
xychart-beta
    title "OpenOSINT/OpenOSINT 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1944 --> 2138
    line [1960, 1965, 1971, 1973, 1975, 1977, 1979, 2016, 2054, 2057, 2062, 2065, 2068, 2073, 2076, 2083, 2088, 2092, 2096, 2097, 2098, 2107, 2110, 2115, 2117, 2122]
```

2026-11-23 1,960 → 2026-12-22 2,122（+162）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4ca07671cb1b` · [字段定义](../../DATASET.md)*
