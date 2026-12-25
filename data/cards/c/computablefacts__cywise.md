# computablefacts/cywise

⭐ 20 · PHP · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/computablefacts/cywise) · [官网](https://cywise.io) · 组织维护

**面向中小企业与 TPE/PME 的自托管网络安全扫描与监控平台**

Cywise 提供自托管与 SaaS 两种形态的网络安全平台：持续扫描基础设施检测 5 万余种漏洞并给出修复建议、基于 OSSEC 规则的 Linux/Windows 加固审计、通过 Osquery 采集安全事件、CPU/存储等指标监控，以及 SSO 接入（OAuth 2.0/SAML/OpenID Connect）。AI 部分：CyberBuddy 通过 Telegram/WhatsApp 以自然语言操作平台并结合 RAG 知识库回答问题，SOC Operator 自主分析安全事件并输出 NORMAL/SUSPECT/ANORMAL 判定。自托管部署需 Docker、git 与 Linux 主机，AI 功能需自备 DeepInfra API key；数据泄露监控为 SaaS 独有。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持续漏洞扫描：检测 50,000+ 漏洞，按严重性分级并给出修复动作
- 基于 OSSEC 规则的主机加固审计与 Osquery 安全事件采集
- CyberBuddy：自然语言通过 Telegram/WhatsApp 操作平台，RAG 检索内部文档
- SOC Operator 自主分析事件，输出判定、置信度与修复建议

## 适用场景

- 扫描互联网暴露的网站与内网服务器并跟进漏洞修复
- 对 Linux/Windows 服务器执行安全基线加固审计
- 让 AI 通过聊天工具回答安全操作问题并执行监控指令
- 用 AI 自动分级安全事件并获取初步处置建议

## 场景标签

`网络安全` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L106: **Votre expert en cybersécurité, disponible 24/7.** Avec Cywise, posez toutes vos questions sur la cybersécurité o
> L181: L'Opérateur SOC est un agent spécialisé dans l'analyse d'événements de sécurité. Il agit comme un analyste de nive
> L48: :white_check_mark: auto-hébergé :white_check_mark: SaaS

## 星数曲线

```mermaid
xychart-beta
    title "computablefacts/cywise 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5aa4fadafdbe` · [字段定义](../../DATASET.md)*
