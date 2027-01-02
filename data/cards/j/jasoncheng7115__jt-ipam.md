# jasoncheng7115/jt-ipam

⭐ 161 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**自托管 IP 地址管理工具，深度集成 DNS/DHCP/监控与本地 LLM**

自 Python/FastAPI + Vue + PostgreSQL 构建的自托管 IPAM，操作流程对 phpIPAM 用户熟悉但从零开发。核心能力是多系统集成：读取多种 DNS/DHCP 服务器、防火墙、虚拟化平台、Kubernetes、监控（LibreNMS/Zabbix/Checkmk）与 Wazuh 等数据，聚合主机、地址与 MAC 信息；提供 IP 变更评估、扫描代理、拓扑绘制。AI 部分：通过本地 LLM Server（或 OpenAI 兼容端点）提供自然语言查询与语义搜索、IP 取证问答、未授权 IP 分类卡片，并暴露 MCP server 供外部 LLM 客户端操作 IPAM。许可证 AGPL-3.0，由 Jason Tools Co., Ltd. 开发。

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

- 自然语言查询与语义搜索，LLM Server 默认自托管，数据不出主机
- MCP server（stdio 与 Streamable HTTP）供外部 LLM 客户端驱动 IPAM
- IP 变更评估：列出 DNS/DHCP/防火墙/监控等所有引用点并分级输出报告
- 扫描代理支持大子网真实掩码扫描（如 /8）与分段代理上报

## 适用场景

- 替代手工表格管理企业内网 IP 与子网
- 变更 IP 前评估 DNS/防火墙/监控等受影响服务
- 通过对话询问某 IP 的历史归属与证据时间线
- 与 LibreNMS/OPNsense/Proxmox 等现有设施联动做网络资产盘点

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L16: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users
> L36: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `c241a5231304` · [字段定义](../../DATASET.md)*
