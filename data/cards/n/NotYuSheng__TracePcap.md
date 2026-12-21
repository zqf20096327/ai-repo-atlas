# NotYuSheng/TracePcap

⭐ 72 · Java · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/NotYuSheng/TracePcap) · [官网](https://notyusheng.github.io/TracePcap/) · 个人维护

**自托管 PCAP 网络取证分析平台：还原设备、拓扑与威胁**

从数据包捕获文件出发重建网络全貌：上传 PCAP/PCAPNG 后自动识别设备并分类（路由器/IoT/手机等）、重建会话与流量走向、提取传输文件，并经 tshark、nDPI、Suricata 做威胁检测与自定义规则告警；支持跨捕获对比监控网络变化，生成 PDF 报告。本地 LLM 为可选功能，用于生成事件叙述与问答。后端 Spring Boot、前端 React，以 Docker Compose 全容器运行，数据不出本机，可离线部署。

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

- 从纯流量还原设备清单、网络拓扑与会话重建
- 内置 Suricata IDS 与 nDPI/JA3/TLS 分析，支持自定义检测规则
- 可选本地 LLM 生成带证据的事件叙述与问答
- 完全离线运行，支持 Helm 部署到 Kubernetes

## 适用场景

- 只拿到一份抓包文件时做网络审计与资产盘点
- 事件响应中从包证据重建攻击过程
- 渗透测试前从捕获流量测绘未知网络
- 教学与研究场景下探索来源不明的捕获

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: knowledge of the network. Upload packet captures (PCAP or PCAPNG) and it works out which devices
> L61: - **Turn on the AI features** (story, chat, insights): point `LLM_API_BASE_URL` in `.env` at a

## 星数曲线

```mermaid
xychart-beta
    title "NotYuSheng/TracePcap 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 56 --> 73
    line [57, 58, 62, 63, 66, 68, 69, 70, 71, 72, 72]
```

2026-11-22 57 → 2026-12-21 72（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `874845dd2f7c` · [字段定义](../../DATASET.md)*
