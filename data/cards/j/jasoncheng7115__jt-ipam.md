# jasoncheng7115/jt-ipam

⭐ 140 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**自托管 IPAM：管理 IP 地址并深度集成 DNS/防火墙/监控与本地 LLM**

以 Python/FastAPI 与 Vue 构建的自托管 IP 地址管理（IPAM）系统，操作流程参照 phpIPAM 但独立开发。核心机制是对 DNS、DHCP、LibreNMS、Zabbix/Checkmk、Kubernetes、Proxmox/VMware/Hyper-V/OpenStack、OPNsense/pfSense/FortiGate/Palo Alto 等设施的大量只读集成，用于地址盘点、IP 变更评估与监控覆盖缺口检测；扫描代理通过 SNMP 采集 ARP/MAC/拓扑。AI 部分：本地 LLM 提供自然语言查询与语义搜索（默认自托管 LLM Server，数据不出主机），并附带 MCP 服务器供外部 LLM 客户端驱动 IPAM，另有防火墙规则变更哨兵与 IP 取证对话。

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

- 对 DNS、DHCP、防火墙、监控、虚拟化、Kubernetes 等设施的只读深度集成
- 本地 LLM 自然语言查询与语义搜索（默认自托管，可选 OpenAI 兼容端点）
- 内置 MCP 服务器，外部 LLM 客户端可驱动 IPAM
- IP 变更评估：列出地址引用位置并输出 PDF/Word/ODF 报告

## 适用场景

- 集中管理企业内网 IP 地址与子网
- 变更前评估某 IP/设备在各集成系统中的引用与影响
- 通过自然语言查询与 AI 分流卡片定位可疑 IP

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users
> L34: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 120 --> 141
    line [126, 121, 131, 133, 134, 136, 137, 138, 139, 140, 140]
```

2026-11-02 126 → 2026-12-05 140（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `722a4069bf3c` · [字段定义](../../DATASET.md)*
