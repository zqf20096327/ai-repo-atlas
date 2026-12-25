# 0xPratikPatil/NmapMCP

⭐ 11 · Python · 推送 2026-10-11 · [GitHub](https://github.com/0xPratikPatil/NmapMCP) · 个人维护

**给安全测试者的 Nmap MCP 服务器：35 个工具供 AI 助手调用扫描**

将 Nmap 扫描工具接入 Model Context Protocol 的服务器：把 nmap XML 输出解析为结构化 JSON，提供 35 个按用途拆分的工具（SSL/SMB/数据库扫描、DNS 枚举、SSH 审计等）供 MCP 兼容客户端（如 Claude Desktop）调用，并附带扫描历史与 diff、两阶段网络清点、人类可读摘要。内置旗标白名单、目标校验、私网默认限制、并发上限 3、1800 秒硬超时等防护；声明仅限教育与授权测试用途。Python 3.13+ 且需自装 Nmap 7.9+ 二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- nmap XML 输出解析为结构化 JSON，含 OS 指纹、CPE、NSE 结果、traceroute
- 35 个专用扫描工具按类别组织（通用扫描/主机发现/漏洞/协议审计等）
- 扫描历史、结果查询与 diff_scans 结构化差异比对
- 旗标白名单、目标校验、并发限制与硬超时等安全防护

## 适用场景

- 在 Claude Desktop 里用自然语言对自己授权的网络执行扫描与清点
- 前后两次扫描对比，查看端口开放与版本变化
- 对内网主机做 SSL、SMB、数据库等协议审计

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **A production-grade Nmap MCP (Model Context Protocol) server — not a thin wrapper.**
> L5: Most Nmap MCP servers pipe `nmap` output straight to an AI as raw text and call it done. NmapMCP parses nmap's XML o

## 星数曲线

```mermaid
xychart-beta
    title "0xPratikPatil/NmapMCP 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-15", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-29 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `24aab680fe7f` · [字段定义](../../DATASET.md)*
