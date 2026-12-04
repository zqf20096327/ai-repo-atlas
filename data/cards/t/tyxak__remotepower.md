# tyxak/remotepower

⭐ 81 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/tyxak/remotepower) · [官网](https://remotepower.tvipper.com) · 个人维护

**自托管服务器机队监控与远程管理的一体化平台**

面向 Linux/Windows/macOS 主机的自托管监控与远程管理平台：单服务端加每主机一个小型 Python agent（仅出站 HTTPS 轮询），Web UI 覆盖监控告警、资产 CMDB、CVE 扫描（OSV.dev 数据源）、补丁管理、合规报告、帮助台与远程访问。AI 为可选层，可配置本地或云端模型，用于告警的有界只读排查与结论输出，也可整体关闭。服务端为 nginx + Python (gunicorn/Flask)，通过 install-server.sh 或 docker compose 一键部署。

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

- 每主机小型 agent 仅出站轮询，托管主机不开放入站端口
- CVE 扫描基于 OSV.dev，经 CISA KEV 与 EPSS 优先级排序，支持 CycloneDX/SPDX SBOM 导出
- 53 个集成连接器、Prometheus/Grafana 端点、本地 MCP 服务器
- OpenSCAP CIS/STIG/PCI 合规扫描与 PCI DSS/HIPAA/SOC 2 控制映射

## 适用场景

- 在单台机器上自托管整套服务器监控与补丁管理
- 扫描自有主机的 CVE 并导出 SBOM 与合规报告
- 通过浏览器 SSH 终端远程管理 Linux/Windows/macOS 主机
- 为 homelab 或企业机队建 CMDB 与告警体系

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L68: out, and remote management. AI is an optional layer — bring your own local or
> L82: Node.js, no Redis, no Kubernetes. `install-server.sh` or `docker compose up`
> L105: default, or Let's Encrypt if you give it a public domain. There is no nginx

## 星数曲线

```mermaid
xychart-beta
    title "tyxak/remotepower 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-04"]
    y-axis "stars" 74 --> 82
    line [76, 77, 75, 77, 78, 79, 80, 81, 81]
```

2026-11-01 76 → 2026-12-04 81（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9f90b6f9140a` · [字段定义](../../DATASET.md)*
