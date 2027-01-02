# ShadowHorn-Project/ShadowHorn

⭐ 18 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ShadowHorn-Project/ShadowHorn) · [官网](https://shadowhorn-project.github.io/) · 组织维护

**开源 OSINT 与网络威胁情报平台：聚合侦察、图谱与 AI 分析**

统一 OSINT 调查流程的平台：454 站点用户名枚举、邮箱泄露情报、域名攻击面侦察无需 API key 即可运行；目标档案持久化于 MongoDB，用 Cytoscape 渲染带矢量平台徽标的实体图谱；接入多提供商 LLM 生成执行摘要、攻击路径与推荐跳转，另支持离线本地 FLAN；含 7 类 CTI 源 IOC 富集与 STIX 2.1/CSV/PDF 导出，附带单二进制 Go CLI 启动与扫描。面向安全研究者与 SOC 分析人员。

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

- 454 站点用户名枚举（94 个 JSON API 后端）零 API key 运行
- 多提供商 AI 分析师：Gemini/Claude/OpenAI/DeepSeek/OpenRouter 或离线 FLAN
- 7 类 CTI 源 IOC 富集，统一 0–100 风险评分与 STIX 2.1/PDF 导出
- Cytoscape 实体图谱支持 25+ 平台矢量徽标与图案例持久化

## 适用场景

- 跨 400+ 平台排查某个用户名的注册足迹
- 对域名/IP 做被动子域与攻击面侦察并生成报告
- 聚合多个威胁情报源的 IOC 并导出 STIX 报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Open-Source OSINT, Attack-Surface Recon, and Cyber Threat Intelligence platform with interactive entity graphs, mul
> L27: - **Multi-provider AI analyst** — bring your own key for Google Gemini, Anthropic Claude, OpenAI, DeepSeek, or Open

## 星数曲线

```mermaid
xychart-beta
    title "ShadowHorn-Project/ShadowHorn 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 16, 18, 18]
```

2026-12-28 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `630212fa83bc` · [字段定义](../../DATASET.md)*
