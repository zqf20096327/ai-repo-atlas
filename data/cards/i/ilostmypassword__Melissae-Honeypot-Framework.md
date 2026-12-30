# ilostmypassword/Melissae-Honeypot-Framework

⭐ 14 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ilostmypassword/Melissae-Honeypot-Framework) · [官网](https://melissae-documentation.readthedocs.io) · 个人维护

**给蓝队/安全团队的分布式蜜罐框架：诱捕、评分并解释攻击**

分布式蜜罐框架：部署 12 类容器化诱饵（Web、SSH、FTP、Telnet、MySQL、Redis、Modbus/ICS、MQTT、MCP 服务器及 3 个 CVE 诱饵），通过 mTLS 与一次性注册令牌统一管理传感器集群。基于 52 条 YAML 规则按 IP 打分（0-100，良性/可疑/恶意），将共享载荷或凭据的 IP 聚类为攻击活动。提供 React 调查仪表板（会话回放、IOC、GeoIP 地图）、STIX 2.1 导出、只读 API 与可选的 Bedrock AI 分析师 Inspektor。传感器需部署在与生产环境隔离的专用服务器上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 类容器化诱饵，含面向 AI agent 的假 MCP 服务器与 3 个 CVE 诱饵
- 52 条 YAML 规则的 IP 威胁评分（0-100）与攻击活动聚类
- SSH/Telnet/FTP/MySQL/Redis/Web 登录凭据与投递文件（SHA-256）捕获
- Inspektor AI 分析师（Amazon Bedrock）与 PDF 简报导出

## 适用场景

- 在企业网络外围部署诱饵传感器捕获攻击行为
- 对扫描和爆破来源 IP 做自动化评分与聚类溯源
- 通过 AI 分析师对话式调查蜜罐捕获的攻击活动
- 将捕获指标以 STIX 2.1 导出对接威胁情报平台

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  A distributed honeypot framework that lures attackers, scores them, and tells you the story of the attack.
> L38: - **Inspektor AI** : Optional analyst on Amazon Bedrock. Chat with your hive and export PDF briefings.

## 星数曲线

```mermaid
xychart-beta
    title "ilostmypassword/Melissae-Honeypot-Framework 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e0f113948728` · [字段定义](../../DATASET.md)*
