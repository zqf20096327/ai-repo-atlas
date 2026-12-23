# jasoncheng7115/jt-ipam

⭐ 142 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**自托管、深度集成的 IPAM，附本地 LLM 自然语言查询**

jt-ipam 是一个自托管的 IP 地址管理（IPAM）系统，操作流程面向熟悉 phpIPAM 的用户，但基于 Python/FastAPI/Vue/PostgreSQL 从零构建。核心是深度集成：只读对接多种 DNS/DHCP 服务器、LibreNMS、Zabbix、Kubernetes、Proxmox/VMware/Hyper-V/OpenStack、多厂商防火墙（OPNsense、FortiGate、Palo Alto、Check Point 等）、Wazuh、Graylog、RustDesk；提供 IP 变更评估、分布式扫描 agent。本地 AI 部分提供自然语言查询与语义搜索，默认使用自托管 LLM Server，数据不出主机；并含 MCP server 供外部 LLM 客户端驱动 IPAM。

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

- 只读集成 DNS/DHCP、监控、虚拟化、防火墙等多类基础设施
- 本地 LLM 自然语言查询与语义搜索，数据保留在主机内
- 内置 MCP server（stdio 与 Streamable HTTP），外部 LLM 客户端可驱动 IPAM
- IP 变更评估：变更前列出所有引用该地址的位置与影响分级

## 适用场景

- 集中管理跨多hypervisor与防火墙的 IP 地址与主机名映射
- IP 改造/停机前评估哪些服务会受影响
- 用自然语言查询 IPAM 数据并做 IP 取证追溯

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users
> L34: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-04", "2026-12-15", "2026-12-22", "2026-12-23"]
    y-axis "stars" 137 --> 143
    line [138, 139, 140, 141, 142, 142]
```

2026-11-24 138 → 2026-12-23 142（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `80a42551fb81` · [字段定义](../../DATASET.md)*
