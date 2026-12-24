# intuitem/ciso-assistant-community

⭐ 4,817 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/intuitem/ciso-assistant-community) · [官网](https://intuitem.com) · 组织维护

**给安全与合规团队的 GRC 平台：风险管理/合规审计一站式管理**

CISO Assistant 是面向网络安全管理的 GRC 平台，覆盖风险管理、AppSec、合规与审计、第三方风险、业务影响分析、隐私与报告。核心机制为合规与控制措施的解耦设计，支持跨框架复用评估结果；内置 200+ 全球合规框架及自动控制映射，提供 API-first 的 REST API、CLI 与 Kafka 集成以支持自动化。通过 Docker Compose 一键部署，预构建镜像支持多数标准硬件架构；main 分支代码不建议直接用于生产。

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

- 内置 200+ 合规框架与威胁/TTP 目录，支持自动控制映射
- 解耦合规与安全控制的设计，支持跨范围/框架复用评估
- API-first：REST API、CLI、Kafka、webhook 等多种集成通道
- 带 RAG 的 AI 助手与 MCP 支持；Kubernetes (Helm) 部署

## 适用场景

- 统一管理 ISO 27001、NIST CSF 等多个框架的合规审计
- 开展风险评估、风险登记册与整改跟踪
- 对供应商进行第三方风险管理（含 DORA 信息登记）
- 生成面向管理层的安全报告与仪表盘

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L31: - Developed with an **API-first** approach to support both UI interaction and external **automation**,
> L160: - AI assistant with RAG
> L189: CISO Assistant is developed and maintained by Intuitem, a company specialized in Cybersecurity, Cloud, and Data/AI

## 星数曲线

```mermaid
xychart-beta
    title "intuitem/ciso-assistant-community 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4657 --> 4825
    line [4671, 4681, 4686, 4688, 4694, 4695, 4701, 4710, 4716, 4721, 4724, 4726, 4740, 4747, 4753, 4755, 4758, 4763, 4765, 4777, 4785, 4790, 4796, 4801, 4810, 4811]
```

2026-11-25 4,671 → 2026-12-24 4,811（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `80f06b37bfbd` · [字段定义](../../DATASET.md)*
