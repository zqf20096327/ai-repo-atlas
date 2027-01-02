# NotYuSheng/TracePcap

⭐ 74 · Java · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/NotYuSheng/TracePcap) · [官网](https://notyusheng.github.io/TracePcap/) · 个人维护

**给取证分析人员的自托管 PCAP 网络取证分析平台**

Spring Boot + React + PostgreSQL 架构的自托管 PCAP 分析平台，底层调用 tshark、nDPI 与 Suricata 对数据包进行设备识别、网络拓扑重建、会话重组、文件提取与威胁检测，并支持跨多次抓包的变化监控。可选接入本地 OpenAI 兼容 LLM（如 LM Studio 或 Ollama）生成事件叙事与对话查询，仅发送分析结果而非原始数据包。全部在本地运行，支持完全离线部署，输出 PDF 报告、STIX 2.1 指标与 Zeek Intel。需 Docker Compose 与至少 6-8 GB 内存。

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

- 从 PCAP 自动构建设备清单、网络地图与会话记录
- Suricata IDS 告警与 nDPI 应用/TLS（JA3/SNI）风险分析
- 可选本地 LLM 生成带证据的事件叙事与对话查询
- 支持跨抓包的 ARP/MAC 漂移、网关与 VPN 变化监控

## 适用场景

- 只有流量抓包、无资产清单时做网络审计
- 事件响应中从包证据还原攻击过程
- 渗透测试前通过抓包绘制未知网络地图
- 安全课程中演示真实恶意流量案例

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L32: between captures, and an LLM can write up what happened. Everything runs on your own machine,
> L107: **Narrate: plain language, from a local LLM (optional)**
> L141: `docker compose` runs nginx (serving the React web app), a Spring Boot backend, PostgreSQL and

## 星数曲线

```mermaid
xychart-beta
    title "NotYuSheng/TracePcap 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 57 --> 75
    line [58, 62, 63, 66, 68, 69, 70, 71, 72, 73, 74, 74]
```

2026-12-04 58 → 2027-01-02 74（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9a0a97343d94` · [字段定义](../../DATASET.md)*
