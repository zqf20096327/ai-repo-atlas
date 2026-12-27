# jasoncheng7115/jt-ipam

⭐ 157 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**自托管 IPAM，深度集成 DNS/防火墙/监控并带本地 LLM 查询**

自建的自托管 IP 地址管理工具，操作流程参照 phpIPAM 但代码全新（Python/FastAPI + Vue + PostgreSQL）。核心是只读集成层：同步多种 DNS 服务器、DHCP、LibreNMS/Zabbix/Checkmk 监控数据、Proxmox/VMware/Hyper-V/OpenStack/Kubernetes 虚拟化资源、OPNsense/pfSense/FortiGate/Palo Alto 等防火墙策略。本地 LLM 提供自然语言查询、语义搜索、IP 取证对话与未授权 IP 分诊卡片（含防提示注入），并提供 MCP 服务器供外部 LLM 客户端调用。IP 变更评估生成跨集成的引用清单与 PDF/Word 报告。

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

- 本地 LLM 自然语言查询与语义搜索，数据默认不出主机
- MCP 服务器（stdio 与 Streamable HTTP）供外部 LLM 客户端驱动 IPAM
- IP 变更评估：跨 DNS/DHCP/防火墙/监控列引用与影响分级，输出 PDF/Word/ODF 报告
- 扫描代理通过 SNMP 采集 ARP/MAC/LLDP 拓扑，支持 /8 大子网后台探索

## 适用场景

- 统一管理跨多防火墙、虚拟化平台和 Kubernetes 的 IP 地址规划
- 重编号或退役前评估某 IP 在 DNS/防火墙/监控中的所有引用点
- 用自然语言查询 IP 历史归属与 MAC/ARP 绑定做取证
- 为无 LibreNMS 的网段部署扫描代理采集设备信息

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L16: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users
> L36: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 138 --> 148
    line [139, 140, 141, 142, 143, 144, 147]
```

2026-11-28 139 → 2026-12-27 147（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a5bb14d37444` · [字段定义](../../DATASET.md)*
