# anpa1200/adversarygraph

⭐ 36 · HTML · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/anpa1200/adversarygraph) · [官网](https://1200km.com/adversarygraph/) · 个人维护

**自托管 AI 辅助 CTI 到检测的分析工作台**

面向安全分析师的自托管工作台，将威胁报告、IOC 证据、CVE 上下文、恶意软件线索与验证遥测转化为 ATT&CK/ATLAS 映射和检测工程工作项。核心机制包括：混合 RAG（PostgreSQL 全文加 pgvector）、证据到检测的推理链留存、分析员确认后生效的 Navigator 提案、隔离的恶意软件静态分析服务与 PCAP 分析 sidecar。AI 功能为可选配置，AI 产出均为辅助草案，需分析员审核，不作为证据或自主决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 证据→声明→ATT&CK 技术→检测规则→SIEM 结果的全链推理留存
- AI 功能可选：需配置本地 OpenAI 兼容端点或运营商批准的云服务商
- 面向分析员的 MCP 服务器提供只读咨询检索，不自动变更平台
- 九个镜像的 digest-pinned 部署流程与自检脚本

## 适用场景

- 把威胁报告和 IOC 证据整理成 ATT&CK 映射与检测规则候选
- 基于假设的威胁狩猎与查询计划管理
- 企业资产的攻击面梳理与 CVE/KEV 关联分析
- 攻击模拟场景下验证 SIEM 解析与规则逻辑

## 场景标签

`RAG` `网络安全` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5: **Self-hosted AI-assisted CTI-to-detection workbench for ATT&CK mapping, hypothesis-driven threat hunting, Threat Ra
> L153: Edit `.env` and set strong local secrets. AI features are optional for the base
> L154: platform. To use them, configure an approved local OpenAI-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "anpa1200/adversarygraph 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-21", "2026-12-24"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-25 35 → 2026-12-24 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4a7b4d5b93e6` · [字段定义](../../DATASET.md)*
