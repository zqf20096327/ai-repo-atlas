# jasoncheng7115/jt-ipam

⭐ 139 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**面向网络管理员的自托管 IPAM，集成 DNS/DHCP/监控与本地 LLM**

自托管的 IP 地址管理（IPAM）系统，操作流程面向熟悉 phpIPAM 的用户，基于 Python/FastAPI、Vue 与 PostgreSQL 构建。深度集成多种 DNS 与 DHCP 服务器、LibreNMS/Zabbix/Checkmk 监控、主流防火墙与虚拟化平台、Kubernetes、Wazuh 等，读取方式多为只读。AI 部分提供本地 LLM 的自然语言查询与语义搜索、聊天式 IP 取证，以及 MCP server 供外部 LLM 客户端驱动 IPAM。通过扫描代理采集在线状态与 MAC 信息，提供 IP 变更影响评估并输出 PDF/Word/ODF 报告。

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
- MCP server（stdio 与 Streamable HTTP）供外部 LLM 客户端驱动 IPAM
- IP 变更影响评估：跨 DNS/DHCP/防火墙/监控等集成点列出引用与受影响服务
- 扫描代理支持大子网真实掩码扫描与拓扑绘制

## 适用场景

- 集中管理多站点子网、IP 与主机名记录
- 变更 IP 前评估 DNS/DHCP/防火墙等所有引用点
- 通过自然语言查询 IP 归属与历史变更
- 发现未被监控覆盖的地址缺口

## 场景标签

 · 领域:网络运维/IP 地址管理

## 证据(README 行号)

> L14: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users
> L34: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 13 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-30"]
    y-axis "stars" 120 --> 140
    line [123, 124, 125, 126, 121, 131, 133, 134, 136, 137, 138, 139, 139]
```

2026-10-28 123 → 2026-11-30 139（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9b4a678f8279` · [字段定义](../../DATASET.md)*
