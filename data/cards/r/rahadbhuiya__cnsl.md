# rahadbhuiya/cnsl

⭐ 14 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/rahadbhuiya/cnsl) · [官网](https://pypi.org/project/cnsl) · 个人维护

**Linux 服务器的多源日志关联分析与自动 IP 封禁工具**

面向 Linux 服务器的安全工具：同时监视认证、Web、数据库、系统等多路日志流，按源 IP 关联攻击活动（扫描→爆破→撞库），实时产生告警并可通过 iptables/ipset 动态封禁。默认 dry-run 模式，需显式开启 --execute 才真正封禁。提供本地 Web 仪表盘、攻击者指纹、模式学习、多节点联邦，以及 Kubernetes/Helm 部署、Wazuh、SIEM 转发、MITRE ATT&CK 等集成。要求 Linux、Python 3.10+、root 或 CAP_NET_ADMIN。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多日志流关联分析，识别来自同一 IP 的协调攻击
- 动态 iptables/ipset 自动封禁，默认 dry-run
- 本地 Web 仪表盘（17 个标签页）与攻击 Kill Chain 追踪
- Kubernetes DaemonSet 部署与多节点威胁情报联邦

## 适用场景

- 实时检测并自动封禁对服务器的 SSH 爆破与扫描
- 在多台服务器间共享攻击者情报做协同防御
- 接入现有 SIEM/Wazuh 做告警转发与攻击链分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: **Correlated log analysis and automated IP blocking for Linux servers.**
> L105: - Advanced Protections -- Honeytokens, container security, SOAR playbooks, MITRE heatmaps & AI copilot

## 星数曲线

```mermaid
xychart-beta
    title "rahadbhuiya/cnsl 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `39b978badb67` · [字段定义](../../DATASET.md)*
