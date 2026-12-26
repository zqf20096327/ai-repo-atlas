# ShadowHorn-io/ShadowHorn

⭐ 15 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ShadowHorn-io/ShadowHorn) · [官网](https://shadowhorn-io.github.io/) · 个人维护

**面向安全研究员的 OSINT 情报收集与关联分析平台**

基于 React 前端与 Python Flask 后端的 OSINT 与网络威胁情报平台：从 8 个平台（GitHub、Twitter/X、Reddit、Medium、StackOverflow、Snapchat、DuckDuckGo、BreachDirectory）收集个人画像数据，查询 6 个 CTI 源（VirusTotal、Shodan、AbuseIPDB、AlienVault OTX、abuse.ch、NVD）做 IOC 检测；支持多线程与代理运行、Cytoscape 交互图谱、调查案件管理与 PDF/JSON 报告导出。数据关联环节可调用 OpenRouter 模型或本地 FLAN 模型。核心流程围绕免费 API 层设计，仅 BreachDirectory 需付费订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 OSINT 平台收集器支持完整画像与选择性画像，多线程与代理友好
- 6 个 CTI 源聚合 IOC 查询，输出 0–100 统一威胁评分与分级
- 数据关联可选 OpenRouter 6 个免费模型或本地 FLAN 离线推理
- 交互式图谱（OSINT/CTI 双模式）与自动化情报报告导出

## 适用场景

- 以用户名/邮箱/全名为起点做跨平台个人画像收集
- 对 IP、域名、哈希、CVE 做多源 IOC 查询与案件化追踪
- 为管理层生成 OSINT/CTI 调查报告
- 在离线环境下用本地 FLAN 做数据关联

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L25: **ShadowHorn** is a next-generation OSINT (Open Source Intelligence) platform designed for security researchers, in
> L110: ### 🧠 Data Correlation
> L112: - **Analysis**: Uses OpenRouter/OpenAI models or a local FLAN model to analyze patterns in collected data.

## 星数曲线

```mermaid
xychart-beta
    title "ShadowHorn-io/ShadowHorn 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-21 15 → 2026-12-26 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8c3ba7692ceb` · [字段定义](../../DATASET.md)*
