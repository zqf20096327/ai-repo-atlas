# calebevans/mulder

⭐ 120 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/calebevans/mulder) · 个人维护

**本地 DFIR 调查 agent 与 MCP 服务器，分析磁盘镜像与内存转储**

面向数字取证与事件响应的 MCP 服务器与自主调查 agent：检查磁盘镜像、内存转储、网络抓包与事件日志，工具在本地运行，包含证据目录编目、Windows 登录与进程活动关联、pcap DNS 提取；每个案件使用可搜索的 SQLite 数据库与工具调用审计日志。通过 Docker 镜像（Linux AMD64/ARM64）或 uvx/pipx 原生安装运行；agent 版本需配置模型提供商，部分提取器需额外二进制与约 2.2 GB 规则数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 模式经 stdio 提供取证工具，无需模型凭据
- 自主调查 agent 输出 Markdown/HTML 报告、SQLite 数据库与 JSONL 审计日志
- 可导出 IOC 与 ATT&CK Navigator 层
- 附 NIST CFReDS 案例的多模型基准测试记录

## 适用场景

- 对磁盘镜像与内存转储开展本地数字取证调查
- 从数据泄露事件中提取 IOC 并生成 ATT&CK 层
- 在 SIFT/Debian/Ubuntu 工作站上自动化证据编目与事件关联

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: mulder is an MCP server for examining disk images, memory dumps, packet captures, and event logs.
> L64: The full distribution includes an agent that catalogs evidence, extracts records, correlates events across systems,

## 星数曲线

```mermaid
xychart-beta
    title "calebevans/mulder 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 107 --> 121
    line [108, 109, 110, 111, 112, 114, 115, 117, 118, 119, 120, 120]
```

2026-11-22 108 → 2026-12-21 120（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2e22ac189a3c` · [字段定义](../../DATASET.md)*
