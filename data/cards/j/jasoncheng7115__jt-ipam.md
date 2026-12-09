# jasoncheng7115/jt-ipam

⭐ 140 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**自托管 IPAM：深度集成网络设备并带本地 LLM 查询**

由 Jason Tools 公司开发的 IPAM（IP 地址管理）系统，操作流程兼容 phpIPAM 用户习惯，但基于 Python/FastAPI、Vue、PostgreSQL 从零实现。功能覆盖 DNS 同步、DHCP 租约读取、SNMP 扫描代理、监控对账（LibreNMS/Zabbix/Checkmk）、虚拟化与防火墙集成、IP 变更评估报告，以及安全侧 AI（防火墙规则变更哨兵、IP 取证问答、未授权 IP 分诊卡）。AI 部分默认使用自托管 LLM Server，数据不出本机，另提供 MCP server 供外部 LLM 客户端调用 IPAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 自然语言查询与语义搜索，默认自托管不外传数据
- 提供 MCP server（stdio 与 Streamable HTTP）供外部 LLM 客户端驱动 IPAM
- 只读集成 DNS/DHCP/防火墙/监控/虚拟化/Kubernetes 等多类系统
- IP 变更评估：列出变更影响的引用位置并生成 PDF/Word/ODF 报告

## 适用场景

- 为多防火墙、多虚拟化环境统一管理 IP 地址与子网
- 在更换或下线地址前评估影响的 DNS/DHCP/防火墙引用
- 通过对话查询某 IP 的历史归属与变更证据时间线
- 发现 Zabbix/Checkmk 未覆盖但 IPAM 已有主机名的地址

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users
> L34: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-26", "2026-12-04", "2026-12-09"]
    y-axis "stars" 132 --> 141
    line [133, 134, 136, 137, 138, 139, 140, 140]
```

2026-11-10 133 → 2026-12-09 140（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `a8d62a3ed1d5` · [字段定义](../../DATASET.md)*
