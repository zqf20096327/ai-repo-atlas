# NotYuSheng/TracePcap

⭐ 74 · Java · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/NotYuSheng/TracePcap) · [官网](https://notyusheng.github.io/TracePcap/) · 个人维护

**自托管 PCAP 网络取证分析工具：离线重建设备、拓扑与威胁**

面向网络取证的自托管 PCAP 分析平台：上传 PCAP/PCAPNG 后，基于 tshark、nDPI 与 Suricata 从流量中识别设备与类型、重建会话与载荷、提取文件、输出 IDS 告警与 JA3/TLS 分析，并支持跨多次抓包监控网络变化。可选接入本地 LLM（OpenAI 兼容接口）生成事件叙述与对话式查询，整个流程在本机离线运行。通过 Docker Compose 部署，Spring Boot + React + PostgreSQL + MinIO，另有 Helm chart 支持 Kubernetes。AGPL-3.0 许可。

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

- 设备发现与分类（路由器/IoT/手机等）及同 IP 换用设备的区分
- Suricata IDS 告警与 nDPI 应用、风险、JA3/TLS 分析
- 自建检测规则（地址/端口/JA3/载荷模式）与跨抓包变化监控
- 可选本地 LLM 生成带证据的事件故事与对话查询

## 适用场景

- 仅有抓包文件时从零绘制第三方网络的资产与拓扑
- 事件响应中从数据包证据重建攻击经过
- 渗透测试中对未知网络做流量侦察
- 教学与研究中在无背景信息下探索任意抓包

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L30: are there, what each one is, who talked to whom, and what looks wrong, using tshark, nDPI and
> L32: between captures, and an LLM can write up what happened. Everything runs on your own machine,
> L62:  local or LAN OpenAI-compatible server such as LM Studio or Ollama, never a public API. Everything

## 星数曲线

```mermaid
xychart-beta
    title "NotYuSheng/TracePcap 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 57 --> 75
    line [58, 62, 63, 66, 68, 69, 70, 71, 72, 73, 74, 74]
```

2026-11-28 58 → 2026-12-27 74（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9998acb544a4` · [字段定义](../../DATASET.md)*
