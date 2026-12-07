# Portkey-AI/models

⭐ 147 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Portkey-AI/models) · [官网](https://portkey.ai/models) · 组织维护

**社区维护的 LLM 价格与配置数据库：2,000+ 模型免费 API**

开源的 LLM 定价与配置数据仓库，覆盖 40+ 提供商的 2,000+ 模型，为 Portkey AI Gateway 的成本归因提供数据，供 200+ 企业在每日 400B+ token 流量中使用。提供无需认证的免费 HTTP API，按提供商/模型返回 JSON 价格数据；价格单位为每 token 美分，模式包含缓存读写、音频、图像、批量 API（batch_config）等维度，并记录 web_search、thinking_token 等提供商特有计费单元。维护方式为社区贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 40+ 提供商、2,000+ 模型的定价数据，免费 API 无需认证
- 价格维度含缓存读写、音频 token、图像按质量/尺寸、批量 API
- 记录 thinking_token、web_search、video_seconds 等提供商特有计费单元
- 每 token 美分定价，提供换算公式

## 适用场景

- 为 LLM 应用构建成本归因与计费系统
- 查询各提供商模型的输入/输出/缓存单价
- 跟踪批量 API 定价与折扣规则

## 场景标签

 · 领域:LLM 基础设施/数据集

## 证据(README 行号)

> L11: This repository contains comprehensive pricing and configuration data for LLMs. It powers cost attribution for 200+
> L3:  Accurate pricing for 2,000+ models across 40+ providers. Free API, no auth required.

## 星数曲线

```mermaid
xychart-beta
    title "Portkey-AI/models 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-12-07"]
    y-axis "stars" 142 --> 148
    line [143, 146, 147, 147]
```

2026-11-07 143 → 2026-12-07 147（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6154a340c98c` · [字段定义](../../DATASET.md)*
