# jasoncheng7115/jt-ipam

⭐ 161 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**自托管 IPAM：深度集成 DNS/DHCP/监控/虚拟化的 IP 地址管理**

由 Jason Tools 独立开发的自托管 IP 地址管理（IPAM）系统，操作流程对 phpIPAM 用户熟悉但代码从零构建，基于 Python/FastAPI/Vue/PostgreSQL。核心机制是深度只读集成：多厂商 DNS/DHCP、LibreNMS/Zabbix/Checkmk 监控、Proxmox/VMware/Hyper-V/OpenStack 虚拟化、多家防火墙、Kubernetes、Wazuh 等；内置扫描代理通过 SNMP 采集 ARP/MAC/拓扑。本产品自带 IP 变更评估与报告输出，另提供本地 LLM 自然语言查询、语义搜索、防火墙规则变更哨兵与 MCP server。采用 AGPL-3.0 许可。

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

- 深度集成 DNS 服务器、DHCP、监控（LibreNMS/Zabbix/Checkmk）、虚拟化与多厂商防火墙
- 扫描代理经 SNMP 读取 ARP/MAC 表/LLDP-CDP，绘制拓扑并定位主机
- IP 变更评估：变更前列出全集成引用并输出 PDF/Word/OpenDocument 报告
- 本地 LLM 自然语言查询与语义搜索，附带 MCP server 与提示注入防护的证据隔离

## 适用场景

- 用 IPAM 集中管理子网、DNS 记录与 DHCP 租约并保持一致性
- 网络变更前评估 IP 地址在全环境中的引用与影响
- 通过自然语言或聊天查询 IP 归属与历史变更
- 排查未授权 IP 并核查防火墙规则变化

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: ### An IPAM built for integration
> L36: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never
> L9: FastAPI
> L16: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 137 --> 163
    line [139, 140, 141, 142, 143, 144, 147, 157, 160, 161]
```

2026-12-03 139 → 2027-01-01 161（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ed7ba04841f5` · [字段定义](../../DATASET.md)*
