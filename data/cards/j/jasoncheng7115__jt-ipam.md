# jasoncheng7115/jt-ipam

⭐ 141 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**面向网管的自托管 IPAM，集成 DNS/DHCP/监控/虚拟化与本地 LLM**

Python/FastAPI + Vue + PostgreSQL 构建的自托管 IPAM（IP 地址管理）系统，操作流程对 phpIPAM 用户熟悉但从零独立开发。核心机制为只读深度集成：DNS（PowerDNS、BIND 9 等）、多类 DHCP、LibreNMS/Zabbix/Checkmk 监控、Proxmox/VMware/Hyper-V/OpenStack 虚拟化、多品牌防火墙、Wazuh、Kubernetes 等，并通过可自更新的扫描代理采集 ARP/MAC/拓扑。本地 AI 部分提供自然语言查询与语义搜索（默认自托管 LLM Server，可选 OpenAI 兼容端点）及供外部 LLM 客户端调用的 MCP 服务器；产品自身对设备只读。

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

- 只读集成多类 DNS、DHCP、监控、虚拟化与防火墙设备
- 本地 AI：自然语言查询、语义搜索与 MCP 服务器
- IP 变更评估：变更前列出所有引用点并输出 PDF/Word/ODF 报告
- 分段扫描代理支持 /8 等大子网后台探索

## 适用场景

- 替代手工表格集中管理企业内网 IP 与子网
- 变更前评估某 IP 在 DNS/防火墙/监控中的引用点
- 通过对话查询 IP 历史归属与取证时间线
- 发现 Zabbix 未覆盖但 IPAM 有主机名的监控缺口

## 场景标签

`语义搜索` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: PostgreSQL
> L34: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-04", "2026-12-15", "2026-12-18"]
    y-axis "stars" 136 --> 142
    line [137, 138, 139, 140, 141, 141]
```

2026-11-19 137 → 2026-12-18 141（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9342411058b0` · [字段定义](../../DATASET.md)*
