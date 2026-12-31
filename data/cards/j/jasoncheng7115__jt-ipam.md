# jasoncheng7115/jt-ipam

⭐ 160 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**面向网络运维的自托管 IPAM，集成 DNS/DHCP/监控与本地 LLM**

自托管的 IP 地址管理（IPAM）系统，操作流程对 phpIPAM 用户熟悉但基于 Python/FastAPI/Vue/PostgreSQL 从头构建。核心机制是深度集成：DNS（PowerDNS、BIND 9 等）、DHCP（OPNsense、Windows DHCP、Kea、ISC DHCP）、监控（LibreNMS/Zabbix/Checkmk）、虚拟化（Proxmox、ESXi、Hyper-V、OpenStack）、防火墙（OPNsense、FortiGate、Palo Alto 等只读采集）与 Wazuh，通过只读 SNMP 扫描代理自动发现主机，提供 IP 变更评估报告与地址冲突异常分类。AI 部分包括自然语言查询、语义搜索、IP 取证的对话式追问，以及针对未授权 IP 的 AI 分诊卡片。以 AGPL-3.0 许可，由 Jason Tools 公司维护。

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

- 自然语言查询与语义搜索，默认走自托管 LLM Server，数据不出主机
- IP 变更评估：跨 DNS/DHCP/防火墙/监控/虚拟化列出地址引用与影响分级
- SNMP 扫描代理读取 ARP/MAC 表/LLDP 邻居绘制拓扑，支持 /8 大子网扫描
- MCP 服务器（stdio 与 Streamable HTTP）供外部 LLM 客户端驱动 IPAM

## 适用场景

- 集中管理跨多个 DNS/DHCP 服务器的 IP 地址与租约
- 变更 IP 或退役设备前评估所有受影响的服务引用
- 排查 IP 归属：查询某 IP 的历史变更、ARP/MAC 绑定与主机名来源
- 自动发现子网设备并与监控、安全工具做覆盖缺口比对

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L16: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users
> L36: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 137 --> 162
    line [139, 140, 141, 142, 143, 144, 147, 157, 160, 160]
```

2026-12-02 139 → 2026-12-31 160（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a295a0c4ab13` · [字段定义](../../DATASET.md)*
