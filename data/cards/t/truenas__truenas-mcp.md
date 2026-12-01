# truenas/truenas-mcp

⭐ 140 · Go · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/truenas/truenas-mcp) · [官网](https://truenas.com) · 组织维护

**TrueNAS 的 MCP 服务器：让 AI 助手用自然语言管理 NAS**

为 TrueNAS 提供的 MCP 服务器，运行在本地，连接 TrueNAS API，使 Claude 等 AI 助手能以自然语言查询和管理系统。功能覆盖监控指标、存储池/数据集/快照、SMB/NFS 共享、应用管理、系统维护、网络配置、目录服务、账户管理、虚拟机操作与容量规划。安全机制包括 --read-only 只读模式、破坏性操作需显式确认、密钥脱敏与 TLS 指纹固定。项目处于 early access，接口可能变化，需 TrueNAS 25.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 覆盖监控、存储、快照、应用、网络、虚拟机等 TrueNAS 管理操作
- --read-only 只读模式与破坏性操作显式确认机制
- 发送给助手的输出中自动脱敏密钥
- 提供 macOS/Linux/Windows 多平台二进制与 Go 源码构建

## 适用场景

- 通过对话查询 NAS 健康状态、磁盘与告警信息
- 让 AI 助手代为管理数据集、快照与共享
- 以只读模式让助手做容量规划与增长趋势分析
- 对话式执行应用安装、升级与虚拟机电源控制

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: # TrueNAS MCP Server
> L6: An MCP server for TrueNAS. It runs on your computer, connects to the TrueNAS API, and lets an AI assistant such as C
> L63: If you used `truenas-mcp setup`, paste the snippet it printed (`--print-config` picks `claude-desktop`, `claude-cod

## 星数曲线

```mermaid
xychart-beta
    title "truenas/truenas-mcp 星数(近 20 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 96 --> 144
    line [101, 103, 105, 100, 114, 116, 117, 119, 122, 121, 122, 124, 125, 128, 133, 135, 137, 138, 140, 140]
```

2026-10-29 101 → 2026-12-01 140（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `648a34b06404` · [字段定义](../../DATASET.md)*
