# jasoncheng7115/jt-ipam

⭐ 163 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 个人维护 · 中文 README

**面向网络运维的自托管集成型 IPAM（子网/IP 地址管理）**

自托管的 IP 地址管理（IPAM）系统，以集成为核心定位，操作流程参考 phpIPAM 但代码全新实现（Python/FastAPI + Vue + PostgreSQL）。深度集成多类 DNS/DHCP 服务器、LibreNMS/Zabbix/Checkmk 监控、防火墙（OPNsense/pfSense/FortiGate/Palo Alto 等）、虚拟化平台（Proxmox/ESXi/Hyper-V/OpenStack）与 Kubernetes，各集成普遍为只读方式。提供扫描代理、IP 变更评估报告（PDF/Word/OD）、本地 LLM 自然语言查询与语义搜索、MCP server 及防火墙规则变更哨兵等 AI 功能。采用 AGPL-3.0 许可。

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

- 集成 DNS/DHCP/监控/防火墙/虚拟化/Kubernetes 等多类基础设施，多数为只读同步
- 本地 LLM 自然语言查询与语义搜索，数据不出主机，亦可显式指定 OpenAI 兼容端点
- IP 变更评估：列出 DNS/DHCP/防火墙/监控等所有引用位置并按影响分级，输出 PDF/Word 报告
- 扫描代理支持大掩码子网（如 /8）扫描与自更新

## 适用场景

- 集中管理企业内网子网、IP 与主机名记录
- 变更前评估某个 IP/设备在各系统中的引用与影响面
- 通过对话查询 IP 归属、历史变更与取证时间线
- 发现未被监控覆盖的地址与未经授权的 IP

## 场景标签

`语义搜索` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users
> L36: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never
> L38: **IP change assessment**: before renumbering, retiring, switch maintenance or node downtime, list every place acros

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 138 --> 163
    line [140, 141, 142, 143, 144, 147, 157, 160, 161, 161]
```

2026-12-04 140 → 2027-01-02 161（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0017a7dbba9b` · [字段定义](../../DATASET.md)*
