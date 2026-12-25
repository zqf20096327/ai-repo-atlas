# Ward-Software-Defined-Systems/UniFI-Network-SIEM

⭐ 22 · JavaScript · Apache-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/Ward-Software-Defined-Systems/UniFI-Network-SIEM) · [官网](https://www.wsds.io) · 组织维护

**为 UniFi 网络环境提供日志采集、实时安全仪表盘与 AI 威胁分析**

Node.js 单进程应用：UDP 监听 UniFi 控制台/网关 syslog，自动解析 11 类事件（防火墙、威胁、DHCP、DNS、Wi-Fi、VPN 等）存入 SQLite，并可通过 WebSocket 实时流、仪表盘、Leaflet 地图与威胁情报表展示。集成 MaxMind GeoLite2 与 AbuseIPDB 做地理与滥用分数富化。AI 部分为 Threat Hunt 功能：输入 IP 返回本地活动画像、外部情报与流式 AI 威胁评估，支持导出 PDF。运行需 Node.js v24 LTS（22.12+ 可用）；正常安装无需编译（better-sqlite3 提供 N-API 预编译二进制）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UDP syslog 采集与 11 类 UniFi 事件自动解析
- 实时 WebSocket 事件流、仪表盘与地理流量地图
- GeoIP/AbuseIPDB/reverse DNS 异步富化并带缓存
- AI Threat Hunt：IP 威胁画像、流式评估与 PDF 导出

## 适用场景

- 为家庭或办公室的 UniFi 网络搭建自托管 SIEM
- 查看实时防火墙/IDS 事件与地理流量分布
- 对可疑 IP 做一段时间的本地活动与外部情报调查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: A self-contained, **AI-powered** Node.js application that collects syslog from UniFi consoles and gateways, parses a
> L24: - **Threat Hunt (Beta)** — AI-powered threat actor investigation with SSE streaming. Enter any IP and choose a time

## 星数曲线

```mermaid
xychart-beta
    title "Ward-Software-Defined-Systems/UniFI-Network-SIEM 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-24", "2026-12-25"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-26 20 → 2026-12-25 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fa6c0c5a5316` · [字段定义](../../DATASET.md)*
