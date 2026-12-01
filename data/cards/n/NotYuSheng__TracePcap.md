# NotYuSheng/TracePcap

⭐ 58 · Java · MIT · 推送 2026-11-29 · [GitHub](https://github.com/NotYuSheng/TracePcap) · [官网](https://notyusheng.github.io/TracePcap/) · 个人维护

**自托管 PCAP 网络取证分析器，附本地 LLM 事件叙述**

从纯流量抓包重建网络全貌：上传 PCAP/PCAPNG 后，经 tshark、nDPI、Suricata 管线识别设备类型、会话、威胁与异常，生成网络地图与对话清单，支持跨抓包的网络变化监控。可选接入本地或局域网内 OpenAI 兼容 LLM，生成带证据的事件叙述与问答聊天。基于 Spring Boot、React、PostgreSQL、MinIO 的 docker compose 栈，全部本地运行、可离线部署，提供 REST API、角色权限与 PDF 报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备分类与会话重建，区分先后占用同一 IP 的设备
- Suricata IDS 告警与 nDPI/JA3/TLS 风险分析
- 本地 LLM 生成带证据引用的事件叙述与聊天（可选）
- 支持 Keycloak 登录、四种角色与审计日志，可 Helm 部署

## 适用场景

- 拿到一个抓包文件，无任何文档时从零绘制网络资产图
- 事件响应与取证：从包证据重建事件经过
- 渗透测试前期用捕获流量测绘未知网络
- 教学研究：无背景信息下探索任意抓包

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L22: **TracePcap** is for when all you have is the traffic: no documentation, no asset list, no prior
> L26: between captures, and an LLM can write up what happened. Everything runs on your own machine,
> L53: - **Turn on the AI features** (story, chat, insights): point `LLM_API_BASE_URL` in `.env` at a

## 星数曲线

```mermaid
xychart-beta
    title "NotYuSheng/TracePcap 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-22", "2026-11-26", "2026-12-01"]
    y-axis "stars" 53 --> 59
    line [54, 55, 54, 55, 56, 57, 58, 58]
```

2026-10-29 54 → 2026-12-01 58（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b59ab5bc87c0` · [字段定义](../../DATASET.md)*
