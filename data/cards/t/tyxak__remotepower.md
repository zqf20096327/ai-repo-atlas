# tyxak/remotepower

⭐ 81 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/tyxak/remotepower) · [官网](https://remotepower.tvipper.com) · 个人维护

**给服务器团队的自托管一体化监控与远程管理平台**

自托管的服务器集群监控与远程管理应用：Web UI 覆盖监控告警、资产 CMDB、CVE 扫描、补丁管理、合规报告、工单与远程访问；每台主机运行小型 Python agent，仅出站 HTTPS 轮询、无入站端口，支持令牌或 6 位 PIN 注册。服务器栈为 nginx + Python(gunicorn/Flask)，无 Node.js/Redis/K8s，可用 install-server.sh 或 docker compose 一键部署。AI 为可选层：可接本地或云模型，配置后对告警做有界只读调查并给出带证据的结论，也可完全关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 仅出站轮询，托管主机不开入站端口
- CVE 扫描基于 OSV.dev，结合 CISA KEV 与 EPSS 优先级，支持 CycloneDX/SPDX SBOM 导出
- 53 个集成连接器、Prometheus/Grafana 端点与本地 MCP server
- AI 告警调查为可选项，支持本地或云模型，可关闭

## 适用场景

- 自托管统一替代监控、CMDB、补丁与工单等多个独立工具
- 为无法装 agent 的交换机/防火墙/打印机做 SNMP 与 syslog 无代理监控
- 用 OpenSCAP 做 CIS/STIG/PCI 合规扫描与控制映射
- 通过 Terraform/Ansible 目录自动化主机开通与自动补丁

## 场景标签

 · 领域:运维/IT 资产与服务器管理

## 证据(README 行号)

> L68: out, and remote management. AI is an optional layer — bring your own local or
> L69: cloud model, or leave it switched off. With a model configured, it can also
> L80: The stack is small and readable: nginx and Python (gunicorn/Flask) on the

## 星数曲线

```mermaid
xychart-beta
    title "tyxak/remotepower 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-06"]
    y-axis "stars" 74 --> 82
    line [75, 77, 78, 79, 80, 81, 81]
```

2026-11-06 75 → 2026-12-06 81（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7d38e168cb89` · [字段定义](../../DATASET.md)*
