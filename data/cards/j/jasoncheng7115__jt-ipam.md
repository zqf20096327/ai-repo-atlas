# jasoncheng7115/jt-ipam

⭐ 157 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**面向网络运维的自托管 IPAM，深度集成 DNS/DHCP/监控并接入本地 LLM**

自托管、以集成为核心的 IP 地址管理工具，操作流程沿用 phpIPAM 用户习惯但从零开发。支持只读集成多家 DNS/DHCP 服务器、防火墙（OPNsense/pfSense/FortiGate 等）、监控（LibreNMS/Zabbix/Checkmk）、虚拟化与 Kubernetes，自动比对地址变更并生成评估报告。AI 部分：本地 LLM 提供自然语言查询与语义搜索（数据默认不出主机），MCP 服务器允许外部 LLM 客户端驱动 IPAM，另有防火墙规则变更哨兵与未授权 IP 的 AI 分诊卡片。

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

- 本地 LLM 自然语言查询与语义搜索，默认自托管不出主机
- MCP 服务器（stdio 与 Streamable HTTP）供外部 LLM 客户端驱动 IPAM
- IP 变更评估：跨 DNS/DHCP/防火墙/监控列出引用点与影响分级
- 扫描代理支持大子网（如 /8）后台探索与 SNMP 采集

## 适用场景

- 替换或补充现有 phpIPAM 管理企业 IP 地址
- IP 改号/退役前评估所有受影响的 DNS、DHCP、防火墙配置
- 通过对话查询某 IP 的历史归属与安全上下文
- 无 LibreNMS 的网段用扫描代理做 SNMP 采集与主机发现

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L36: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never
> L16: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 138 --> 158
    line [139, 140, 141, 142, 143, 144, 147, 157, 157]
```

2026-11-30 139 → 2026-12-29 157（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1c1020b7bb0c` · [字段定义](../../DATASET.md)*
