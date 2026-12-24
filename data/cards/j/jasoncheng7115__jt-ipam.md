# jasoncheng7115/jt-ipam

⭐ 143 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/jasoncheng7115/jt-ipam) · [官网](https://jasoncheng7115.github.io/jt-ipam/) · 组织维护 · 中文 README

**自托管 IPAM：为网络团队集中管理 IP 并集成 DNS/DHCP/监控与本地 LLM**

自托管的集成导向 IPAM（IP 地址管理），操作流程对 phpIPAM 用户熟悉但从零构建于 Python/FastAPI/Vue/PostgreSQL 栈。深度集成多类 DNS 与 DHCP 服务器（多为只读采集）、LibreNMS/Zabbix/Checkmk 监控、Proxmox/VMware/Hyper-V/OpenStack/Kubernetes 等虚拟化与云平台、防火墙策略同步，以及 Wazuh、Graylog、RustDesk、OCS Inventory。提供扫描代理、IP 变更评估（生成 PDF/Word 报告）与只读约束设计。AI 部分提供本地 LLM 自然语言查询、语义搜索、MCP 服务器及防火墙变更哨兵等安全侧功能。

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

- 本地 LLM 自然语言查询与语义搜索，默认自托管使数据不出主机
- MCP 服务器（stdio 与 Streamable HTTP）供外部 LLM 客户端驱动 IPAM
- 防火墙规则变更哨兵与未经授权 IP 的 AI 分诊卡（含提示注入防护）
- IP 变更评估列出 DNS/DHCP/防火墙/监控等全部引用点并输出报告

## 适用场景

- 替换现有 phpIPAM 时延续熟悉操作流程的自托管 IP 管理
- 重编号或设备退役前评估 IP 变更影响面
- 通过自然语言对话查询 IP 归属与历史变更
- 发现 Zabbix/Checkmk 未覆盖的监控盲区地址

## 场景标签

`语义搜索` `数据分析` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L14: > A self-hosted, integration-focused IPAM, independently developed with an operation flow familiar to phpIPAM users
> L34: - **Local AI**: natural-language queries and semantic search over LLM Server (self-hosted by default, so data never

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-ipam 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-15", "2026-12-22", "2026-12-24"]
    y-axis "stars" 137 --> 143
    line [138, 139, 140, 141, 142, 142]
```

2026-11-25 138 → 2026-12-24 142（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `93c21e41e914` · [字段定义](../../DATASET.md)*
