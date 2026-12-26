# tyxak/remotepower

⭐ 86 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tyxak/remotepower) · [官网](https://remotepower.tvipper.com) · 个人维护

**给自托管服务器团队提供一站式监控、补丁与资产管理**

自托管的 Linux/Windows/macOS 服务器机群监控与远程管理平台：Web UI 覆盖监控告警、资产 CMDB、CVE 扫描、补丁、合规报告、工单与远程访问；被管理主机运行小型 Python agent，仅出站 HTTPS 轮询。技术栈为 nginx + Python (gunicorn/Flask)，无 Node/Redis/K8s。AI 为可选层：可接入本地或云模型做告警分诊与日志攻击排查，也可完全关闭。提供 Docker Compose 一键部署与只读在线演示。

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

- 监控告警、CMDB、CVE 扫描、补丁、合规、工单、远程访问集于一体
- Agent 仅出站轮询，被管理主机不开监听端口
- 可选 AI 层：告警分诊、只读排查取证、定时日志攻击检测（AI hunt）
- OpenSCAP CIS/STIG/PCI 合规扫描，CVE 数据源为 OSV.dev 并结合 CISA KEV/EPSS

## 适用场景

- 把监控、CMDB、补丁和工单从多个独立服务合并到一个自托管平台
- 对没有 agent 的交换机/防火墙/打印机做 SNMP/syslog 无代理监控
- 定期扫描主机 CVE 并导出 SBOM 报告
- 托管机群的 CIS/STIG/PCI 合规检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L68: out, and remote management. AI is an optional layer — bring your own local or
> L83: Node.js, no Redis, no Kubernetes. `install-server.sh` or `docker compose up`

## 星数曲线

```mermaid
xychart-beta
    title "tyxak/remotepower 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 78 --> 87
    line [79, 80, 81, 82, 83, 84, 85, 86, 86]
```

2026-11-27 79 → 2026-12-26 86（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1bf813e66fc9` · [字段定义](../../DATASET.md)*
