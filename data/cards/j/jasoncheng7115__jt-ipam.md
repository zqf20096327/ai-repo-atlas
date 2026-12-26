# jasoncheng7115/jt-ipam

⭐ 144 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**自托管 IPAM：面向网络管理员，集成 DNS/DHCP/监控/虚拟化与本地 LLM**

自建的网络地址管理（IPAM）系统，基于 Python/FastAPI、Vue 与 PostgreSQL，操作流程对 phpIPAM 用户熟悉但代码独立编写。核心机制是只读集成：对接多种 DNS 与 DHCP 服务器（PowerDNS、BIND 9、Kea、Windows DNS/DHCP 等）、LibreNMS/Zabbix/Checkmk 监控、Proxmox/ESXi/Hyper-V/OpenStack 虚拟化、防火墙（OPNsense、FortiGate 等）与 Kubernetes，并提供网段扫描代理。AI 部分为本地 LLM 的自然语言查询、语义搜索、IP 取证问答与防火墙规则变更哨兵，附带 MCP 服务器供外部 LLM 客户端调用；默认自托管 LLM，数据不出主机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读集成 DNS、DHCP、防火墙、监控、虚拟化与 Kubernetes 等多类基础设施
- 本地 LLM 自然语言查询与语义搜索，默认自托管使数据不离开主机
- 防火墙规则变更哨兵与未授权 IP 的 AI 分诊卡片（含提示注入防护）
- IP 变更评估：变更前列出 DNS/DHCP/防火墙/监控等所有引用点并生成报告

## 适用场景

- 集中管理跨多数据中心与云平台的 IP 地址与子网
- 变更前评估某 IP 涉及的 DNS、防火墙、监控引用点
- 用自然语言查询 IP 归属与历史变更记录
- 通过扫描代理自动发现网段内的设备与主机名

## 场景标签

 · 领域:网络运维/IP 地址管理

## 证据(README 行号)

> L14: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users
> L34: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never
> L36: **IP change assessment**: before renumbering, retiring, switch maintenance or node downtime, list every place acros

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 138 --> 145
    line [139, 140, 141, 142, 143, 144]
```

2026-11-27 139 → 2026-12-26 144（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1010a81db786` · [字段定义](../../DATASET.md)*
